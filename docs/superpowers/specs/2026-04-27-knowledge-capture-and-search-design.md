# Knowledge Capture & Search — Design Spec

**Date:** 2026-04-27
**Owner:** kkudumu@gmail.com
**Audience:** Immediate team (handful of people)
**Status:** Approved for plan-writing

---

## Problem

Resolving institutional knowledge requests where my own knowledge is lacking. Requests arrive primarily as Freshservice tickets, secondarily as ad-hoc Slack pings and live questions.

The bottlenecks, ranked:

1. **Discovery** — the answer probably exists in Freshservice tickets, Confluence, shared drives, Slack, or Gmail, but finding it is slow. Often I do not have visibility into the silo (Slack channel, drive, tribe) where the knowledge actually lives.
2. **Routing** — I know who likely knows, but pinging, waiting, and re-explaining is a drag.
3. **Capture** — answers given verbally or in DMs do not end up anywhere reusable, so the same question hits me again later.

## Goals

- Stop losing answers that get given once and never recorded.
- Build, over time, a searchable corpus that addresses the discovery and visibility gap.
- Keep the team's effort cost per captured article near zero.

## Non-goals

- Org-wide rollout, exec sign-off, security review, or change management. This is team-level.
- Solving the routing bottleneck directly. Routing improvements are explicitly out of scope; the assumption is that capture (Phase 1) plus federated search (Phase 2) reduces routing pressure as a side effect.
- Auto-publishing without human review.

## Strategy

Two phases that compound:

- **Phase 1 — Resolution-Capture Loop.** Manual Slack slash command that turns a painful ticket into a published KB article in Freshservice Solutions and Confluence in one round trip.
- **Phase 2 — Federated AI Search Layer.** A separate `/ask` slash command backed by a federated search vendor that indexes Freshservice, Confluence, shared drives, Slack, and Gmail using a service account with broader access than any individual user. The Confluence corpus grown by Phase 1 is one of its richest inputs.

Phase 1 ships first. Phase 2 vendor selection becomes its own brainstorm and spec once Phase 1 is in production and we have data on what is still hard to find.

---

## Phase 1 — Resolution-Capture Loop

### Architecture

A single TypeScript function on the Run On Slack platform (Deno-based, hosted by Slack), exposed as a slash command. No external infrastructure, no servers, no DNS, no reverse proxy.

```
[Slack slash command: /kb-draft <FS-id>]
            |
            v
[Run On Slack function (Deno/TS, hosted by Slack)]
   1. Fetch ticket  -----> Freshservice REST API
   2. Draft article -----> Anthropic API (Claude)
   3. Open modal with draft (user edits + confirms)
   4. Publish ----------> Freshservice Solutions (POST /api/v2/solutions/articles)
                       -> Confluence Cloud REST API (POST /wiki/api/v2/pages)
   5. Reply in thread with both URLs
```

### Trigger and audience

- Slash command: `/kb-draft <freshservice-ticket-id>` — for example, `/kb-draft 12345`.
- Manual only. Fires when the user notices a ticket worth capturing.
- Self-publish. The user reviews and approves their own draft. No SME approval gate.
- Installed in the team's Slack workspace; restricted to a private team channel and DMs.

### Components

| Unit | Responsibility | External dependency |
|---|---|---|
| `fetchTicket(id)` | Fetch ticket, conversation, and resolution notes from Freshservice. Return a typed `TicketContext`. | Freshservice REST, `FRESHSERVICE_API_TOKEN` |
| `draftArticle(ctx)` | Call Claude with a structured prompt; return `{title, summary, body_markdown, tags, confidence}`. | Anthropic API, `ANTHROPIC_API_KEY` |
| `openDraftModal(draft, channel, user)` | Build and open a Slack modal with editable fields and per-destination publish checkboxes. | Slack SDK |
| `publishToFreshservice(article)` | POST to Freshservice Solutions in the configured folder, link the source ticket, return the article URL. | Freshservice REST |
| `publishToConfluence(article)` | POST to Confluence Cloud as a new page under the configured parent, return the page URL. | Confluence REST, `CONFLUENCE_API_TOKEN` |
| `postLinks(channel, threadTs, urls)` | Reply in the original thread with both URLs and the article title. | Slack SDK |

Each unit has a typed interface and one external dependency, so unit tests mock that one dep.

### Data flow

1. **Trigger.** User runs `/kb-draft 12345` in Slack.
2. **Fetch.** `fetchTicket` assembles a `TicketContext`: subject, requester, description, ordered conversation messages (timestamp, author, body), resolution notes, tags, category.
3. **Draft.** `draftArticle` calls Claude with the `TicketContext` and a fixed prompt that returns:
   - `title` — imperative, 80 characters or fewer.
   - `summary` — one or two sentences naming the question this article answers.
   - `body_markdown` — problem, root cause, resolution, prevention; cites the source ticket ID.
   - `tags` — lowercase, hyphenated.
   - `confidence` — `low | med | high`, Claude's self-rated confidence that the ticket conversation actually resolved the question.
4. **Review.** A Slack modal opens pre-filled with every field above and a "Publish to" checkbox group (Freshservice and Confluence, both default on). The confidence value is shown read-only as a hint, not a gate.
5. **Publish.** On modal submit:
   - Article posted to Freshservice Solutions in `KB_FRESHSERVICE_FOLDER_ID`, with the source ticket linked.
   - Page created in Confluence under `CONFLUENCE_PARENT_PAGE_ID` with a `Source:` backlink line at the bottom: `Source: <freshservice-url> - Drafted from ticket #12345`.
6. **Confirm.** The function replies in the original channel or thread with both URLs and the title.

### Configuration and secrets

All stored as Run On Slack environment variables (encrypted at rest by Slack). No secrets in code or repository.

- `FRESHSERVICE_DOMAIN`, `FRESHSERVICE_API_TOKEN`
- `ANTHROPIC_API_KEY`
- `CONFLUENCE_BASE_URL`, `CONFLUENCE_API_TOKEN`, `CONFLUENCE_USER_EMAIL`, `CONFLUENCE_SPACE_KEY`, `CONFLUENCE_PARENT_PAGE_ID`
- `KB_FRESHSERVICE_FOLDER_ID`

### Error handling and edge cases

| Failure mode | Behavior |
|---|---|
| Ticket ID not found in Freshservice | Ephemeral Slack reply: "Ticket #X not found. Check the ID and your API token." Function exits cleanly. |
| Freshservice API timeout or 5xx | One retry with backoff. On second failure, ephemeral error in Slack with the ticket URL so the user can retry manually. |
| Anthropic API failure | One retry. On second failure, the modal opens anyway with the raw `TicketContext` summary in the body field so the user can write the article manually rather than losing the trigger. |
| Confluence publish succeeds, Freshservice fails (or vice versa) | Partial-success reply in Slack listing what published and what didn't, with a `/kb-publish-retry <draft-id>` follow-up command. Drafts are persisted briefly (24 hours) in Slack workflow datastore so retry is cheap. |
| User dismisses the modal | No publish, no retry, no record. The trigger was free; abandoning is free. |
| Duplicate article (same ticket already captured) | Pre-publish check queries Freshservice Solutions for `source_ticket_id` metadata. If found, modal shows a warning and a "Publish anyway as v2" toggle. |
| Token / permission errors | Ephemeral reply naming the failing service and the missing scope or role, so the operator knows exactly what to fix. |

### Testing strategy

- **Unit tests** for each function with mocked external clients. Cover the happy path, every error-handling row above, and prompt-shape tests for `draftArticle` (golden output for two or three representative ticket fixtures).
- **Integration tests** against a Freshservice sandbox and a dedicated Confluence test space. Run on demand, not on every commit, since they hit real APIs.
- **Manual smoke test** before each release: capture one real ticket end-to-end into a `KB - Test` Confluence parent page and a sandbox Freshservice folder, then delete.

### Setup prerequisites (team-level, one-time)

1. Slack workspace on a Pro plan or higher (required for the Run On Slack platform).
2. Freshservice API token with read access to tickets and write access to Solutions in the chosen folder.
3. Confluence Cloud API token plus a designated parent page ("Team KB / Captured from tickets") and space key.
4. Anthropic API key with billing attached.
5. `slack` CLI installed locally; app deployed via `slack deploy`.
6. A team-private channel (`#team-kb`) where the slash command is exercised and confirmation messages land.

### Success metrics

Measured at the 30-day, 60-day, and 90-day marks after Phase 1 ships:

- **Articles published per week** — leading indicator of habit formation. Target: at least three per week sustained by week four.
- **Articles per active capturer** — distribution check; if it is heavily skewed to one user, we have an adoption problem.
- **Time from `/kb-draft` to publish** — should be under three minutes median. If it climbs, the modal is too heavy or the draft quality is too low.
- **Repeat-question rate** — qualitative; track tickets that ask the same question as an existing captured article. Goal: that number falls quarter over quarter.

---

## Phase 2 — Federated AI Search Layer (sketch)

Deferred. Specified as its own brainstorm and design once Phase 1 has produced enough Confluence content to be worth searching across.

**Shape.** A `/ask <natural-language-question>` Slack slash command that hits a federated search vendor configured to index Freshservice (tickets and Solutions), Confluence, the team's shared drives, Slack channel history, and Gmail. The vendor uses a service account with broader access than any individual user, which is what addresses the visibility-into-silos problem identified in the original problem statement.

**Vendors to evaluate during Phase 2 brainstorm:**

- Glean (commercial, mature connectors)
- Onyx (open-source, self-host)
- Atlassian Rovo (if already on the Atlassian stack)
- Microsoft 365 Copilot (if on M365)
- Custom Anthropic-API RAG over a vector store the team owns

**Why not now.** Federated search has cost, security review, and connector configuration overhead that only pays off when the corpus is dense. Phase 1 makes the corpus dense enough to be worth searching. Phase 2 starts when "I asked Phase 1 search and could not find it" becomes a regular complaint.

**Continuity from Phase 1 to Phase 2.** The Confluence parent page used by Phase 1 (`CONFLUENCE_PARENT_PAGE_ID`) becomes a known-quality, high-signal corpus the Phase 2 vendor indexes first.

---

## Open questions

- None blocking the implementation plan. Vendor selection for Phase 2 is intentionally deferred.

## Out of scope

- Auto-trigger on ticket close, escalation detection, SME approval workflow — all considered and rejected for Phase 1 in favor of a manual, self-publish loop.
- Slack-Workflow-Builder-only (no-code) implementation — rejected in favor of Run On Slack TypeScript so logic stays in one surface.
- Routing/expert-finder automation — explicitly a non-goal.
