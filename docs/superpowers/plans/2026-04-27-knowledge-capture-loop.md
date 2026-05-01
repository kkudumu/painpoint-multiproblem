# Knowledge Capture Loop Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship a Slack slash command (`/kb-draft <ticket-id>`) that turns a Freshservice ticket into a published KB article in both Freshservice Solutions and Confluence on confirm.

**Architecture:** A single Run On Slack TypeScript app (Deno runtime, hosted by Slack). The slash-command path runs a custom function that fetches the ticket, drafts the article with the Anthropic API, opens a Slack modal, and on view-submit publishes to both destinations and posts the URLs back into the originating thread. A small datastore caches drafts for retry.

**Tech Stack:** Deno (TypeScript), Run On Slack platform via the `slack` CLI, deno_std test runner, Anthropic SDK (npm: import), Freshservice REST v2, Confluence Cloud REST v2.

---

## Spec Reference

Source spec: `docs/superpowers/specs/2026-04-27-knowledge-capture-and-search-design.md` (Phase 1 only).

## File Structure

```
.
|- deno.jsonc                 # Deno config + import map
|- slack.json                 # slack CLI config
|- manifest.ts                # App manifest: name, scopes, functions, workflows, datastores
|- functions/
|  |- kb_draft/
|  |  |- definition.ts        # Custom function definition (input/output shape)
|  |  |- handler.ts           # Orchestrator: fetch -> draft -> open modal
|  |  |- handler_test.ts
|  |  |- types.ts             # TicketContext, Article, DraftRecord
|  |  |- fetch_ticket.ts
|  |  |- fetch_ticket_test.ts
|  |  |- draft_article.ts
|  |  |- draft_article_test.ts
|  |  |- modal.ts             # buildDraftModal(view payload)
|  |  |- modal_test.ts
|  |  |- duplicate_check.ts
|  |  |- duplicate_check_test.ts
|  |- kb_publish/
|  |  |- handler.ts           # View-submission handler: publish to both, reply with URLs
|  |  |- handler_test.ts
|  |  |- publish_freshservice.ts
|  |  |- publish_freshservice_test.ts
|  |  |- publish_confluence.ts
|  |  |- publish_confluence_test.ts
|  |- kb_publish_retry/
|  |  |- handler.ts           # /kb-publish-retry <draft-id>
|  |  |- handler_test.ts
|- workflows/
|  |- kb_draft_workflow.ts    # Wires slash command -> kb_draft function
|  |- kb_publish_retry_workflow.ts
|- triggers/
|  |- kb_draft_command.ts     # Slash command trigger
|  |- kb_publish_retry_command.ts
|- datastores/
|  |- draft_cache.ts          # 24h TTL on drafts pending publish/retry
|- README.md                  # Setup, deploy, troubleshooting
```

---

## Task 1: Initialize git repo, scaffold Run On Slack project, lock toolchain

**Files:**
- Create: `.gitignore`
- Create: `slack.json`
- Create: `deno.jsonc`
- Create: `manifest.ts`
- Create: `README.md`

- [ ] **Step 1: Initialize git**

```bash
git init
git config user.email "$(git config --global user.email || echo kkudumu@gmail.com)"
git config user.name "$(git config --global user.name || echo 'Kudu Mu')"
```

- [ ] **Step 2: Create `.gitignore`**

```
.slack/
.env
.env.*
!.env.example
node_modules/
.DS_Store
deno.lock
coverage/
```

- [ ] **Step 3: Create `slack.json`**

```json
{
  "hooks": {
    "get-hooks": "deno run --allow-read --allow-net --allow-env https://deno.land/x/deno_slack_hooks@2.0.0/mod.ts"
  }
}
```

- [ ] **Step 4: Create `deno.jsonc`**

```jsonc
{
  "imports": {
    "deno-slack-sdk/": "https://deno.land/x/deno_slack_sdk@2.13.0/",
    "deno-slack-api/": "https://deno.land/x/deno_slack_api@2.7.0/",
    "anthropic": "npm:@anthropic-ai/sdk@^0.32.0",
    "std/": "https://deno.land/std@0.224.0/"
  },
  "tasks": {
    "test": "deno test --allow-env --allow-net=api.anthropic.com,api.freshservice.com,*.atlassian.net",
    "fmt": "deno fmt",
    "lint": "deno lint"
  }
}
```

- [ ] **Step 5: Create minimal `manifest.ts`**

```typescript
import { Manifest } from "deno-slack-sdk/mod.ts";

export default Manifest({
  name: "kb-capture",
  description: "Turn Freshservice tickets into published KB articles.",
  icon: "assets/icon.png",
  functions: [],
  workflows: [],
  outgoingDomains: [
    "api.anthropic.com",
    "api.freshservice.com",
    // Confluence Cloud lives under your tenant: <tenant>.atlassian.net
  ],
  datastores: [],
  botScopes: [
    "commands",
    "chat:write",
    "chat:write.public",
  ],
});
```

- [ ] **Step 6: Create `README.md` skeleton**

```markdown
# kb-capture

Slack-hosted bot that captures Freshservice tickets into published KB articles in Freshservice Solutions and Confluence.

## Prerequisites
- Slack workspace on Pro plan or higher
- `slack` CLI installed (`brew install slack-cli` or platform equivalent)
- Deno >= 1.45
- API tokens: Freshservice, Anthropic, Confluence

## Setup
1. `slack login`
2. Copy `.env.example` to `.env` and fill in tokens
3. `slack run` for local dev
4. `slack deploy` for production
```

- [ ] **Step 7: Initial commit**

```bash
git add .gitignore slack.json deno.jsonc manifest.ts README.md
git commit -m "chore: scaffold kb-capture run-on-slack app"
```

---

## Task 2: Define shared types

**Files:**
- Create: `functions/kb_draft/types.ts`

- [ ] **Step 1: Write the failing test**

Create `functions/kb_draft/types_test.ts`:

```typescript
import { assertEquals } from "std/assert/mod.ts";
import type { TicketContext, Article, DraftRecord, Confidence } from "./types.ts";

Deno.test("TicketContext shape compiles with required fields", () => {
  const ctx: TicketContext = {
    id: 12345,
    subject: "Printer offline",
    requesterName: "Jane Doe",
    requesterEmail: "jane@example.com",
    description: "It does not print.",
    conversation: [
      { author: "Jane", role: "requester", at: "2026-04-25T10:00:00Z", body: "Help" },
    ],
    resolutionNotes: "Restarted spooler service.",
    tags: ["printer", "windows"],
    category: "Hardware",
    sourceUrl: "https://acme.freshservice.com/a/tickets/12345",
  };
  assertEquals(ctx.id, 12345);
});

Deno.test("Article shape compiles with required fields", () => {
  const a: Article = {
    title: "Restart Print Spooler When Printer Reports Offline",
    summary: "What to do when a Windows print spooler hangs.",
    bodyMarkdown: "## Problem\n...",
    tags: ["printer", "windows"],
    confidence: "high" as Confidence,
    sourceTicketId: 12345,
    sourceTicketUrl: "https://acme.freshservice.com/a/tickets/12345",
  };
  assertEquals(a.confidence, "high");
});
```

- [ ] **Step 2: Run test, expect failure**

Run: `deno test functions/kb_draft/types_test.ts`
Expected: FAIL with "Module not found".

- [ ] **Step 3: Implement `types.ts`**

```typescript
export type Confidence = "low" | "med" | "high";

export interface ConversationMessage {
  author: string;
  role: "requester" | "agent" | "system";
  at: string; // ISO 8601
  body: string;
}

export interface TicketContext {
  id: number;
  subject: string;
  requesterName: string;
  requesterEmail: string;
  description: string;
  conversation: ConversationMessage[];
  resolutionNotes: string;
  tags: string[];
  category: string;
  sourceUrl: string;
}

export interface Article {
  title: string;
  summary: string;
  bodyMarkdown: string;
  tags: string[];
  confidence: Confidence;
  sourceTicketId: number;
  sourceTicketUrl: string;
}

export interface DraftRecord {
  draftId: string;          // ULID
  createdAt: string;         // ISO 8601
  channelId: string;
  threadTs: string | null;
  userId: string;
  article: Article;
  publishedFreshserviceUrl: string | null;
  publishedConfluenceUrl: string | null;
}
```

- [ ] **Step 4: Run test, expect pass**

Run: `deno test functions/kb_draft/types_test.ts`
Expected: PASS (2 tests).

- [ ] **Step 5: Commit**

```bash
git add functions/kb_draft/types.ts functions/kb_draft/types_test.ts
git commit -m "feat(types): define TicketContext, Article, DraftRecord"
```

---

## Task 3: Implement `fetchTicket` against Freshservice REST

**Files:**
- Create: `functions/kb_draft/fetch_ticket.ts`
- Create: `functions/kb_draft/fetch_ticket_test.ts`

Freshservice authenticates with HTTP Basic: `${API_KEY}:X`. Endpoints:
- `GET /api/v2/tickets/:id?include=stats,requester,conversations`
- `GET /api/v2/tickets/:id/conversations` (if not embedded)

- [ ] **Step 1: Write the failing happy-path test**

```typescript
import { assertEquals, assertRejects } from "std/assert/mod.ts";
import { fetchTicket } from "./fetch_ticket.ts";

const TICKET_FIXTURE = {
  ticket: {
    id: 12345,
    subject: "Printer offline",
    description_text: "It does not print.",
    requester: { name: "Jane Doe", email: "jane@example.com" },
    tags: ["printer"],
    category: "Hardware",
    custom_fields: { resolution_notes: "Restarted spooler." },
    conversations: [
      { from_email: "jane@example.com", body_text: "Help", created_at: "2026-04-25T10:00:00Z", incoming: true },
      { from_email: "agent@acme.com", body_text: "Try restart.", created_at: "2026-04-25T10:05:00Z", incoming: false },
    ],
  },
};

Deno.test("fetchTicket returns normalized TicketContext", async () => {
  const stubFetch: typeof fetch = (url, _init) => {
    const u = String(url);
    if (u.endsWith("/api/v2/tickets/12345?include=conversations,requester")) {
      return Promise.resolve(new Response(JSON.stringify(TICKET_FIXTURE), { status: 200 }));
    }
    throw new Error(`Unexpected URL: ${u}`);
  };

  const ctx = await fetchTicket(12345, {
    domain: "acme.freshservice.com",
    apiToken: "fake",
    fetchImpl: stubFetch,
  });

  assertEquals(ctx.id, 12345);
  assertEquals(ctx.subject, "Printer offline");
  assertEquals(ctx.requesterName, "Jane Doe");
  assertEquals(ctx.conversation.length, 2);
  assertEquals(ctx.conversation[0].role, "requester");
  assertEquals(ctx.conversation[1].role, "agent");
  assertEquals(ctx.resolutionNotes, "Restarted spooler.");
  assertEquals(ctx.sourceUrl, "https://acme.freshservice.com/a/tickets/12345");
});

Deno.test("fetchTicket throws TicketNotFoundError on 404", async () => {
  const stubFetch: typeof fetch = () =>
    Promise.resolve(new Response("Not found", { status: 404 }));

  await assertRejects(
    () => fetchTicket(99999, { domain: "acme.freshservice.com", apiToken: "fake", fetchImpl: stubFetch }),
    Error,
    "Ticket 99999 not found",
  );
});
```

- [ ] **Step 2: Run test, expect failure**

Run: `deno test functions/kb_draft/fetch_ticket_test.ts`
Expected: FAIL ("Module not found").

- [ ] **Step 3: Implement `fetch_ticket.ts`**

```typescript
import type { ConversationMessage, TicketContext } from "./types.ts";

export interface FetchTicketDeps {
  domain: string;            // e.g. "acme.freshservice.com"
  apiToken: string;
  fetchImpl?: typeof fetch;
}

export class TicketNotFoundError extends Error {}

export async function fetchTicket(id: number, deps: FetchTicketDeps): Promise<TicketContext> {
  const f = deps.fetchImpl ?? fetch;
  const url = `https://${deps.domain}/api/v2/tickets/${id}?include=conversations,requester`;
  const res = await f(url, {
    headers: {
      Authorization: "Basic " + btoa(`${deps.apiToken}:X`),
      Accept: "application/json",
    },
  });

  if (res.status === 404) throw new TicketNotFoundError(`Ticket ${id} not found`);
  if (!res.ok) throw new Error(`Freshservice ${res.status}: ${await res.text()}`);

  const json = await res.json();
  const t = json.ticket;

  const conversation: ConversationMessage[] = (t.conversations ?? []).map((c: {
    from_email?: string;
    body_text?: string;
    created_at: string;
    incoming: boolean;
  }) => ({
    author: c.from_email ?? "system",
    role: c.incoming ? "requester" : "agent",
    at: c.created_at,
    body: c.body_text ?? "",
  }));

  return {
    id: t.id,
    subject: t.subject,
    requesterName: t.requester?.name ?? "",
    requesterEmail: t.requester?.email ?? "",
    description: t.description_text ?? "",
    conversation,
    resolutionNotes: t.custom_fields?.resolution_notes ?? "",
    tags: t.tags ?? [],
    category: t.category ?? "",
    sourceUrl: `https://${deps.domain}/a/tickets/${id}`,
  };
}
```

- [ ] **Step 4: Run test, expect pass**

Run: `deno test functions/kb_draft/fetch_ticket_test.ts`
Expected: PASS (2 tests).

- [ ] **Step 5: Commit**

```bash
git add functions/kb_draft/fetch_ticket.ts functions/kb_draft/fetch_ticket_test.ts
git commit -m "feat(fetch): pull and normalize Freshservice ticket"
```

---

## Task 4: Implement `draftArticle` against the Anthropic API

**Files:**
- Create: `functions/kb_draft/draft_article.ts`
- Create: `functions/kb_draft/draft_article_test.ts`

This calls Claude. The unit test mocks the Anthropic client; integration is verified later in the smoke task.

- [ ] **Step 1: Write the failing test**

```typescript
import { assertEquals } from "std/assert/mod.ts";
import { draftArticle, type AnthropicClient } from "./draft_article.ts";
import type { TicketContext } from "./types.ts";

const ctx: TicketContext = {
  id: 12345,
  subject: "Printer offline",
  requesterName: "Jane Doe",
  requesterEmail: "jane@example.com",
  description: "It does not print.",
  conversation: [
    { author: "jane@example.com", role: "requester", at: "2026-04-25T10:00:00Z", body: "Help" },
    { author: "agent@acme.com", role: "agent", at: "2026-04-25T10:05:00Z", body: "Restart spooler" },
  ],
  resolutionNotes: "Restarted spooler.",
  tags: ["printer"],
  category: "Hardware",
  sourceUrl: "https://acme.freshservice.com/a/tickets/12345",
};

Deno.test("draftArticle parses model JSON into Article", async () => {
  const fakeJson = {
    title: "Restart Print Spooler When Printer Reports Offline",
    summary: "Use this when Windows reports a printer offline despite a healthy connection.",
    body_markdown: "## Problem\n...\n## Resolution\nRestart spooler.",
    tags: ["printer", "windows", "spooler"],
    confidence: "high",
  };

  const client: AnthropicClient = {
    createMessage: async () => ({
      content: [{ type: "text", text: "```json\n" + JSON.stringify(fakeJson) + "\n```" }],
    }),
  };

  const article = await draftArticle(ctx, { client, model: "claude-opus-4-7" });
  assertEquals(article.title, fakeJson.title);
  assertEquals(article.confidence, "high");
  assertEquals(article.sourceTicketId, 12345);
  assertEquals(article.sourceTicketUrl, ctx.sourceUrl);
  assertEquals(article.tags, fakeJson.tags);
});

Deno.test("draftArticle throws on malformed model output", async () => {
  const client: AnthropicClient = {
    createMessage: async () => ({ content: [{ type: "text", text: "not json at all" }] }),
  };
  let threw = false;
  try {
    await draftArticle(ctx, { client, model: "claude-opus-4-7" });
  } catch (_e) {
    threw = true;
  }
  assertEquals(threw, true);
});
```

- [ ] **Step 2: Run test, expect failure**

Run: `deno test functions/kb_draft/draft_article_test.ts`
Expected: FAIL ("Module not found").

- [ ] **Step 3: Implement `draft_article.ts`**

```typescript
import type { Article, Confidence, TicketContext } from "./types.ts";

export interface AnthropicMessageResponse {
  content: Array<{ type: string; text: string }>;
}

export interface AnthropicClient {
  createMessage(args: {
    model: string;
    system: string;
    user: string;
    maxTokens: number;
  }): Promise<AnthropicMessageResponse>;
}

export interface DraftDeps {
  client: AnthropicClient;
  model: string;
}

const SYSTEM_PROMPT = `You write short, accurate internal KB articles from IT support tickets.
Return ONLY valid JSON in a fenced code block, with this exact shape:
{
  "title": string (imperative, max 80 chars),
  "summary": string (1-2 sentences naming the question),
  "body_markdown": string (sections: ## Problem, ## Root cause, ## Resolution, ## Prevention),
  "tags": string[] (lowercase, hyphenated, 2-5 entries),
  "confidence": "low" | "med" | "high"
}
Set confidence to "low" if the conversation does not actually contain a verified resolution.`;

export async function draftArticle(ctx: TicketContext, deps: DraftDeps): Promise<Article> {
  const userPrompt = renderUserPrompt(ctx);
  const res = await deps.client.createMessage({
    model: deps.model,
    system: SYSTEM_PROMPT,
    user: userPrompt,
    maxTokens: 2048,
  });

  const text = res.content.map((c) => c.text).join("\n");
  const parsed = extractJson(text);

  return {
    title: String(parsed.title).slice(0, 80),
    summary: String(parsed.summary),
    bodyMarkdown: String(parsed.body_markdown),
    tags: Array.isArray(parsed.tags) ? parsed.tags.map(String) : [],
    confidence: (["low", "med", "high"].includes(parsed.confidence) ? parsed.confidence : "low") as Confidence,
    sourceTicketId: ctx.id,
    sourceTicketUrl: ctx.sourceUrl,
  };
}

function renderUserPrompt(ctx: TicketContext): string {
  const convo = ctx.conversation
    .map((m) => `[${m.at}] ${m.role} (${m.author}): ${m.body}`)
    .join("\n");
  return [
    `Ticket #${ctx.id}: ${ctx.subject}`,
    `Category: ${ctx.category}`,
    `Tags: ${ctx.tags.join(", ")}`,
    `Requester: ${ctx.requesterName} <${ctx.requesterEmail}>`,
    "",
    `Description:\n${ctx.description}`,
    "",
    `Conversation:\n${convo}`,
    "",
    `Resolution notes:\n${ctx.resolutionNotes}`,
  ].join("\n");
}

function extractJson(text: string): Record<string, unknown> {
  const fence = text.match(/```(?:json)?\s*([\s\S]+?)```/);
  const raw = fence ? fence[1] : text;
  try {
    return JSON.parse(raw);
  } catch (e) {
    throw new Error(`Model did not return valid JSON: ${(e as Error).message}\nGot: ${text.slice(0, 200)}`);
  }
}
```

- [ ] **Step 4: Run test, expect pass**

Run: `deno test functions/kb_draft/draft_article_test.ts`
Expected: PASS (2 tests).

- [ ] **Step 5: Add a thin Anthropic client adapter**

Create `functions/kb_draft/anthropic_client.ts`:

```typescript
import Anthropic from "anthropic";
import type { AnthropicClient } from "./draft_article.ts";

export function makeAnthropicClient(apiKey: string): AnthropicClient {
  const sdk = new Anthropic({ apiKey });
  return {
    createMessage: async ({ model, system, user, maxTokens }) => {
      const res = await sdk.messages.create({
        model,
        system,
        max_tokens: maxTokens,
        messages: [{ role: "user", content: user }],
      });
      return {
        content: res.content
          .filter((b) => b.type === "text")
          .map((b) => ({ type: "text", text: (b as { text: string }).text })),
      };
    },
  };
}
```

- [ ] **Step 6: Commit**

```bash
git add functions/kb_draft/draft_article.ts functions/kb_draft/draft_article_test.ts functions/kb_draft/anthropic_client.ts
git commit -m "feat(draft): generate Article via Anthropic API with JSON-fenced output"
```

---

## Task 5: Implement `publishToFreshservice`

**Files:**
- Create: `functions/kb_publish/publish_freshservice.ts`
- Create: `functions/kb_publish/publish_freshservice_test.ts`

Freshservice Solutions API:
- `POST /api/v2/solutions/articles` body: `{ title, description, folder_id, status, tags }` (status `2` = published)

- [ ] **Step 1: Write the failing test**

```typescript
import { assertEquals } from "std/assert/mod.ts";
import { publishToFreshservice } from "./publish_freshservice.ts";
import type { Article } from "../kb_draft/types.ts";

const article: Article = {
  title: "Restart Print Spooler When Printer Reports Offline",
  summary: "Quick recovery for the most common printer outage.",
  bodyMarkdown: "## Problem\n...",
  tags: ["printer", "windows"],
  confidence: "high",
  sourceTicketId: 12345,
  sourceTicketUrl: "https://acme.freshservice.com/a/tickets/12345",
};

Deno.test("publishToFreshservice posts article and returns URL", async () => {
  let captured: { url: string; body: Record<string, unknown> } | null = null;
  const stubFetch: typeof fetch = (url, init) => {
    captured = { url: String(url), body: JSON.parse(String(init?.body)) };
    return Promise.resolve(
      new Response(JSON.stringify({ article: { id: 9988 } }), { status: 201 }),
    );
  };

  const articleUrl = await publishToFreshservice(article, {
    domain: "acme.freshservice.com",
    apiToken: "fake",
    folderId: 42,
    fetchImpl: stubFetch,
  });

  assertEquals(articleUrl, "https://acme.freshservice.com/a/solutions/articles/9988");
  assertEquals(captured!.url, "https://acme.freshservice.com/api/v2/solutions/articles");
  assertEquals(captured!.body.folder_id, 42);
  assertEquals(captured!.body.status, 2);
  assertEquals(captured!.body.title, article.title);
});
```

- [ ] **Step 2: Run test, expect failure**

Run: `deno test functions/kb_publish/publish_freshservice_test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement `publish_freshservice.ts`**

```typescript
import type { Article } from "../kb_draft/types.ts";

export interface PublishFreshserviceDeps {
  domain: string;
  apiToken: string;
  folderId: number;
  fetchImpl?: typeof fetch;
}

export async function publishToFreshservice(article: Article, deps: PublishFreshserviceDeps): Promise<string> {
  const f = deps.fetchImpl ?? fetch;
  const description = renderHtmlBody(article);

  const res = await f(`https://${deps.domain}/api/v2/solutions/articles`, {
    method: "POST",
    headers: {
      Authorization: "Basic " + btoa(`${deps.apiToken}:X`),
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      title: article.title,
      description,
      folder_id: deps.folderId,
      status: 2, // 1=draft, 2=published
      tags: article.tags,
    }),
  });

  if (!res.ok) throw new Error(`Freshservice publish failed ${res.status}: ${await res.text()}`);
  const json = await res.json();
  const id = json.article?.id;
  if (!id) throw new Error("Freshservice did not return an article id");
  return `https://${deps.domain}/a/solutions/articles/${id}`;
}

function renderHtmlBody(article: Article): string {
  const md = article.bodyMarkdown
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;");
  const sourceLine = `<p><em>Source: <a href="${article.sourceTicketUrl}">${article.sourceTicketUrl}</a> &middot; Drafted from ticket #${article.sourceTicketId}</em></p>`;
  return `<pre>${md}</pre>${sourceLine}`;
}
```

Note: Freshservice Solutions accepts HTML in `description`. We wrap the markdown in `<pre>` for now; a follow-up can swap in a markdown-to-HTML pass if rendering quality matters.

- [ ] **Step 4: Run test, expect pass**

Run: `deno test functions/kb_publish/publish_freshservice_test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add functions/kb_publish/publish_freshservice.ts functions/kb_publish/publish_freshservice_test.ts
git commit -m "feat(publish): publish Article to Freshservice Solutions"
```

---

## Task 6: Implement `publishToConfluence`

**Files:**
- Create: `functions/kb_publish/publish_confluence.ts`
- Create: `functions/kb_publish/publish_confluence_test.ts`

Confluence Cloud REST v2:
- `POST /wiki/api/v2/pages` body: `{ spaceId, parentId, title, body: { representation: "storage", value: <html> } }`
- Auth: Basic with `email:api_token`

- [ ] **Step 1: Write the failing test**

```typescript
import { assertEquals } from "std/assert/mod.ts";
import { publishToConfluence } from "./publish_confluence.ts";
import type { Article } from "../kb_draft/types.ts";

const article: Article = {
  title: "Restart Print Spooler When Printer Reports Offline",
  summary: "Quick recovery for the most common printer outage.",
  bodyMarkdown: "## Problem\nPrinter reports offline.",
  tags: ["printer", "windows"],
  confidence: "high",
  sourceTicketId: 12345,
  sourceTicketUrl: "https://acme.freshservice.com/a/tickets/12345",
};

Deno.test("publishToConfluence creates page under parent and returns URL", async () => {
  let captured: { url: string; body: Record<string, unknown> } | null = null;
  const stubFetch: typeof fetch = (url, init) => {
    captured = { url: String(url), body: JSON.parse(String(init?.body)) };
    return Promise.resolve(
      new Response(JSON.stringify({
        id: "555",
        _links: { webui: "/spaces/TEAM/pages/555/Restart+Spooler" },
      }), { status: 200 }),
    );
  };

  const pageUrl = await publishToConfluence(article, {
    baseUrl: "https://acme.atlassian.net",
    userEmail: "kb@acme.com",
    apiToken: "fake",
    spaceId: "12345",
    parentPageId: "98765",
    fetchImpl: stubFetch,
  });

  assertEquals(pageUrl, "https://acme.atlassian.net/wiki/spaces/TEAM/pages/555/Restart+Spooler");
  assertEquals(captured!.url, "https://acme.atlassian.net/wiki/api/v2/pages");
  assertEquals(captured!.body.parentId, "98765");
  assertEquals(captured!.body.spaceId, "12345");
  assertEquals(captured!.body.title, article.title);
});
```

- [ ] **Step 2: Run test, expect failure**

Run: `deno test functions/kb_publish/publish_confluence_test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement `publish_confluence.ts`**

```typescript
import type { Article } from "../kb_draft/types.ts";

export interface PublishConfluenceDeps {
  baseUrl: string;        // https://acme.atlassian.net
  userEmail: string;
  apiToken: string;
  spaceId: string;
  parentPageId: string;
  fetchImpl?: typeof fetch;
}

export async function publishToConfluence(article: Article, deps: PublishConfluenceDeps): Promise<string> {
  const f = deps.fetchImpl ?? fetch;
  const html = renderStorageHtml(article);

  const res = await f(`${deps.baseUrl}/wiki/api/v2/pages`, {
    method: "POST",
    headers: {
      Authorization: "Basic " + btoa(`${deps.userEmail}:${deps.apiToken}`),
      "Content-Type": "application/json",
      Accept: "application/json",
    },
    body: JSON.stringify({
      spaceId: deps.spaceId,
      parentId: deps.parentPageId,
      title: article.title,
      status: "current",
      body: {
        representation: "storage",
        value: html,
      },
    }),
  });

  if (!res.ok) throw new Error(`Confluence publish failed ${res.status}: ${await res.text()}`);
  const json = await res.json();
  const webui = json._links?.webui;
  if (!webui) throw new Error("Confluence response missing _links.webui");
  return `${deps.baseUrl}/wiki${webui}`;
}

function renderStorageHtml(article: Article): string {
  const escaped = article.bodyMarkdown
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;");
  const tagsLine = article.tags.length
    ? `<p><strong>Tags:</strong> ${article.tags.map((t) => `<code>${t}</code>`).join(" ")}</p>`
    : "";
  const sourceLine = `<p><em>Source: <a href="${article.sourceTicketUrl}">${article.sourceTicketUrl}</a> &middot; Drafted from ticket #${article.sourceTicketId}</em></p>`;
  return `<p>${article.summary}</p>${tagsLine}<pre>${escaped}</pre>${sourceLine}`;
}
```

- [ ] **Step 4: Run test, expect pass**

Run: `deno test functions/kb_publish/publish_confluence_test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add functions/kb_publish/publish_confluence.ts functions/kb_publish/publish_confluence_test.ts
git commit -m "feat(publish): create Confluence page under parent and return URL"
```

---

## Task 7: Build the draft modal

**Files:**
- Create: `functions/kb_draft/modal.ts`
- Create: `functions/kb_draft/modal_test.ts`

The modal pre-fills every field of the Article and adds two destination checkboxes. The `private_metadata` field carries the `draftId` so the view-submission handler can recover the draft from the datastore.

- [ ] **Step 1: Write the failing test**

```typescript
import { assertEquals, assert } from "std/assert/mod.ts";
import { buildDraftModal } from "./modal.ts";
import type { Article } from "./types.ts";

const article: Article = {
  title: "Restart Print Spooler When Printer Reports Offline",
  summary: "Quick recovery.",
  bodyMarkdown: "## Problem\n...",
  tags: ["printer", "windows"],
  confidence: "med",
  sourceTicketId: 12345,
  sourceTicketUrl: "https://acme.freshservice.com/a/tickets/12345",
};

Deno.test("buildDraftModal produces a modal view with required blocks", () => {
  const view = buildDraftModal(article, { draftId: "01HX...", channelId: "C123", threadTs: null, userId: "U123" });
  assertEquals(view.type, "modal");
  assertEquals(view.callback_id, "kb_publish_submit");
  assert(view.private_metadata && view.private_metadata.includes("01HX..."));
  const blockIds = view.blocks.map((b: { block_id?: string }) => b.block_id).filter(Boolean);
  assert(blockIds.includes("title"));
  assert(blockIds.includes("summary"));
  assert(blockIds.includes("body"));
  assert(blockIds.includes("tags"));
  assert(blockIds.includes("destinations"));
});
```

- [ ] **Step 2: Run test, expect failure**

Run: `deno test functions/kb_draft/modal_test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement `modal.ts`**

```typescript
import type { Article } from "./types.ts";

export interface ModalContext {
  draftId: string;
  channelId: string;
  threadTs: string | null;
  userId: string;
}

export function buildDraftModal(article: Article, ctx: ModalContext): Record<string, unknown> {
  const confidenceLabel = { low: "low (review carefully)", med: "med", high: "high" }[article.confidence];

  return {
    type: "modal",
    callback_id: "kb_publish_submit",
    private_metadata: JSON.stringify(ctx),
    title: { type: "plain_text", text: "Review KB Draft" },
    submit: { type: "plain_text", text: "Publish" },
    close: { type: "plain_text", text: "Cancel" },
    blocks: [
      {
        type: "context",
        elements: [{
          type: "mrkdwn",
          text: `Drafted from <${article.sourceTicketUrl}|ticket #${article.sourceTicketId}> &middot; confidence: *${confidenceLabel}*`,
        }],
      },
      {
        type: "input",
        block_id: "title",
        label: { type: "plain_text", text: "Title" },
        element: { type: "plain_text_input", action_id: "value", initial_value: article.title, max_length: 80 },
      },
      {
        type: "input",
        block_id: "summary",
        label: { type: "plain_text", text: "Summary" },
        element: { type: "plain_text_input", action_id: "value", initial_value: article.summary, multiline: true },
      },
      {
        type: "input",
        block_id: "body",
        label: { type: "plain_text", text: "Body (Markdown)" },
        element: { type: "plain_text_input", action_id: "value", initial_value: article.bodyMarkdown, multiline: true },
      },
      {
        type: "input",
        block_id: "tags",
        label: { type: "plain_text", text: "Tags (comma-separated)" },
        element: { type: "plain_text_input", action_id: "value", initial_value: article.tags.join(", ") },
      },
      {
        type: "input",
        block_id: "destinations",
        label: { type: "plain_text", text: "Publish to" },
        element: {
          type: "checkboxes",
          action_id: "value",
          initial_options: [
            { value: "freshservice", text: { type: "plain_text", text: "Freshservice Solutions" } },
            { value: "confluence", text: { type: "plain_text", text: "Confluence" } },
          ],
          options: [
            { value: "freshservice", text: { type: "plain_text", text: "Freshservice Solutions" } },
            { value: "confluence", text: { type: "plain_text", text: "Confluence" } },
          ],
        },
      },
    ],
  };
}

export function readDraftModalSubmission(view: {
  state: { values: Record<string, Record<string, { value?: string; selected_options?: Array<{ value: string }> }>> };
  private_metadata: string;
}): { ctx: ModalContext; edited: { title: string; summary: string; bodyMarkdown: string; tags: string[] }; destinations: { freshservice: boolean; confluence: boolean } } {
  const v = view.state.values;
  const ctx: ModalContext = JSON.parse(view.private_metadata);
  const dest = v.destinations.value.selected_options?.map((o) => o.value) ?? [];
  return {
    ctx,
    edited: {
      title: v.title.value.value ?? "",
      summary: v.summary.value.value ?? "",
      bodyMarkdown: v.body.value.value ?? "",
      tags: (v.tags.value.value ?? "").split(",").map((t) => t.trim()).filter(Boolean),
    },
    destinations: {
      freshservice: dest.includes("freshservice"),
      confluence: dest.includes("confluence"),
    },
  };
}
```

- [ ] **Step 4: Run test, expect pass**

Run: `deno test functions/kb_draft/modal_test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add functions/kb_draft/modal.ts functions/kb_draft/modal_test.ts
git commit -m "feat(modal): build editable draft modal and reader for view submissions"
```

---

## Task 8: Datastore for draft cache

**Files:**
- Create: `datastores/draft_cache.ts`
- Modify: `manifest.ts` (register the datastore)

The draft cache holds drafts for 24h between modal-open and publish, plus retry support.

- [ ] **Step 1: Create `datastores/draft_cache.ts`**

```typescript
import { DefineDatastore, Schema } from "deno-slack-sdk/mod.ts";

export const DraftCacheDatastore = DefineDatastore({
  name: "draft_cache",
  primary_key: "draft_id",
  attributes: {
    draft_id: { type: Schema.types.string },
    created_at: { type: Schema.types.string },
    channel_id: { type: Schema.types.string },
    thread_ts: { type: Schema.types.string },
    user_id: { type: Schema.types.string },
    article_json: { type: Schema.types.string },
    published_freshservice_url: { type: Schema.types.string },
    published_confluence_url: { type: Schema.types.string },
  },
});
```

- [ ] **Step 2: Register the datastore in `manifest.ts`**

Replace the `manifest.ts` file content (full replacement, since the file is small):

```typescript
import { Manifest } from "deno-slack-sdk/mod.ts";
import { DraftCacheDatastore } from "./datastores/draft_cache.ts";

export default Manifest({
  name: "kb-capture",
  description: "Turn Freshservice tickets into published KB articles.",
  icon: "assets/icon.png",
  functions: [],
  workflows: [],
  outgoingDomains: [
    "api.anthropic.com",
    "api.freshservice.com",
  ],
  datastores: [DraftCacheDatastore],
  botScopes: [
    "commands",
    "chat:write",
    "chat:write.public",
    "datastore:read",
    "datastore:write",
  ],
});
```

Note: Confluence outgoing domain is per-tenant (e.g., `acme.atlassian.net`) — add the actual tenant during deployment.

- [ ] **Step 3: Commit**

```bash
git add datastores/draft_cache.ts manifest.ts
git commit -m "feat(datastore): add draft_cache for 24h draft persistence"
```

---

## Task 9: `kb_draft` function — orchestrate fetch -> draft -> open modal

**Files:**
- Create: `functions/kb_draft/definition.ts`
- Create: `functions/kb_draft/handler.ts`
- Create: `functions/kb_draft/handler_test.ts`
- Modify: `manifest.ts` (register function)

- [ ] **Step 1: Create the function definition**

`functions/kb_draft/definition.ts`:

```typescript
import { DefineFunction, Schema } from "deno-slack-sdk/mod.ts";

export const KbDraftFunction = DefineFunction({
  callback_id: "kb_draft",
  title: "Draft KB article from Freshservice ticket",
  source_file: "functions/kb_draft/handler.ts",
  input_parameters: {
    properties: {
      ticket_id: { type: Schema.types.number },
      channel_id: { type: Schema.slack.types.channel_id },
      thread_ts: { type: Schema.types.string },
      user_id: { type: Schema.slack.types.user_id },
      interactivity: { type: Schema.slack.types.interactivity },
    },
    required: ["ticket_id", "channel_id", "user_id", "interactivity"],
  },
  output_parameters: { properties: {}, required: [] },
});
```

- [ ] **Step 2: Write the failing handler test**

`functions/kb_draft/handler_test.ts`:

```typescript
import { assertEquals } from "std/assert/mod.ts";
import { runKbDraft } from "./handler.ts";
import type { TicketContext, Article } from "./types.ts";

Deno.test("runKbDraft fetches, drafts, persists, and opens modal", async () => {
  const ticketCtx: TicketContext = {
    id: 12345, subject: "x", requesterName: "y", requesterEmail: "y@z",
    description: "", conversation: [], resolutionNotes: "", tags: [], category: "",
    sourceUrl: "https://acme.freshservice.com/a/tickets/12345",
  };
  const article: Article = {
    title: "T", summary: "s", bodyMarkdown: "b", tags: [], confidence: "low",
    sourceTicketId: 12345, sourceTicketUrl: ticketCtx.sourceUrl,
  };
  const calls: string[] = [];

  const out = await runKbDraft({
    inputs: { ticket_id: 12345, channel_id: "C1", thread_ts: "", user_id: "U1", interactivity: { interactivity_pointer: "trigger" } },
    deps: {
      fetchTicket: async () => { calls.push("fetch"); return ticketCtx; },
      draftArticle: async () => { calls.push("draft"); return article; },
      saveDraft: async (rec) => { calls.push("save:" + rec.draftId.length); },
      openView: async () => { calls.push("openView"); return { ok: true }; },
      now: () => "2026-04-27T00:00:00Z",
      ulid: () => "01HXTESTULID0000000000000",
    },
  });

  assertEquals(out.error, undefined);
  assertEquals(calls, ["fetch", "draft", "save:26", "openView"]);
});
```

- [ ] **Step 3: Run test, expect failure**

Run: `deno test functions/kb_draft/handler_test.ts`
Expected: FAIL.

- [ ] **Step 4: Implement `handler.ts`**

```typescript
import { SlackFunction } from "deno-slack-sdk/mod.ts";
import { KbDraftFunction } from "./definition.ts";
import { fetchTicket as realFetchTicket } from "./fetch_ticket.ts";
import { draftArticle as realDraftArticle } from "./draft_article.ts";
import { makeAnthropicClient } from "./anthropic_client.ts";
import { buildDraftModal } from "./modal.ts";
import type { Article, DraftRecord, TicketContext } from "./types.ts";
import { DraftCacheDatastore } from "../../datastores/draft_cache.ts";

export interface RunDeps {
  fetchTicket: (id: number) => Promise<TicketContext>;
  draftArticle: (ctx: TicketContext) => Promise<Article>;
  saveDraft: (rec: DraftRecord) => Promise<void>;
  openView: (args: { trigger_id: string; view: Record<string, unknown> }) => Promise<{ ok: boolean; error?: string }>;
  now: () => string;
  ulid: () => string;
}

export interface RunInputs {
  inputs: {
    ticket_id: number;
    channel_id: string;
    thread_ts?: string;
    user_id: string;
    interactivity: { interactivity_pointer: string };
  };
  deps: RunDeps;
}

export async function runKbDraft({ inputs, deps }: RunInputs): Promise<{ outputs?: Record<string, unknown>; error?: string }> {
  try {
    const ctx = await deps.fetchTicket(inputs.ticket_id);
    const article = await deps.draftArticle(ctx);
    const draftId = deps.ulid();
    const rec: DraftRecord = {
      draftId,
      createdAt: deps.now(),
      channelId: inputs.channel_id,
      threadTs: inputs.thread_ts ?? null,
      userId: inputs.user_id,
      article,
      publishedFreshserviceUrl: null,
      publishedConfluenceUrl: null,
    };
    await deps.saveDraft(rec);

    const view = buildDraftModal(article, {
      draftId, channelId: inputs.channel_id, threadTs: rec.threadTs, userId: inputs.user_id,
    });
    const r = await deps.openView({ trigger_id: inputs.interactivity.interactivity_pointer, view });
    if (!r.ok) return { error: `views.open failed: ${r.error}` };
    return { outputs: {} };
  } catch (e) {
    return { error: (e as Error).message };
  }
}

export default SlackFunction(KbDraftFunction, async ({ inputs, env, client }) => {
  const ulid = () => crypto.randomUUID().replace(/-/g, "").slice(0, 26).toUpperCase();
  const anthropic = makeAnthropicClient(env.ANTHROPIC_API_KEY);

  return runKbDraft({
    inputs: {
      ticket_id: inputs.ticket_id,
      channel_id: inputs.channel_id,
      thread_ts: inputs.thread_ts,
      user_id: inputs.user_id,
      interactivity: inputs.interactivity,
    },
    deps: {
      fetchTicket: (id) => realFetchTicket(id, {
        domain: env.FRESHSERVICE_DOMAIN,
        apiToken: env.FRESHSERVICE_API_TOKEN,
      }),
      draftArticle: (ctx) => realDraftArticle(ctx, { client: anthropic, model: "claude-opus-4-7" }),
      saveDraft: async (rec) => {
        const r = await client.apps.datastore.put({
          datastore: DraftCacheDatastore.name,
          item: {
            draft_id: rec.draftId,
            created_at: rec.createdAt,
            channel_id: rec.channelId,
            thread_ts: rec.threadTs ?? "",
            user_id: rec.userId,
            article_json: JSON.stringify(rec.article),
            published_freshservice_url: rec.publishedFreshserviceUrl ?? "",
            published_confluence_url: rec.publishedConfluenceUrl ?? "",
          },
        });
        if (!r.ok) throw new Error(`datastore.put failed: ${r.error}`);
      },
      openView: (args) => client.views.open(args),
      now: () => new Date().toISOString(),
      ulid,
    },
  });
});
```

- [ ] **Step 5: Register function in `manifest.ts`**

Edit `manifest.ts`: add the import and put `KbDraftFunction` in the `functions` array:

```typescript
import { KbDraftFunction } from "./functions/kb_draft/definition.ts";
// ...
functions: [KbDraftFunction],
```

- [ ] **Step 6: Run test, expect pass**

Run: `deno test functions/kb_draft/handler_test.ts`
Expected: PASS.

- [ ] **Step 7: Commit**

```bash
git add functions/kb_draft/definition.ts functions/kb_draft/handler.ts functions/kb_draft/handler_test.ts manifest.ts
git commit -m "feat(kb_draft): orchestrator fetches, drafts, persists, opens modal"
```

---

## Task 10: `kb_publish` view-submission handler — publish to both, reply with URLs

**Files:**
- Create: `functions/kb_publish/handler.ts`
- Create: `functions/kb_publish/handler_test.ts`
- Modify: `functions/kb_draft/handler.ts` (register `addViewSubmissionHandler`)

- [ ] **Step 1: Write the failing test**

`functions/kb_publish/handler_test.ts`:

```typescript
import { assertEquals } from "std/assert/mod.ts";
import { runKbPublish } from "./handler.ts";
import type { Article } from "../kb_draft/types.ts";

const baseArticle: Article = {
  title: "T", summary: "s", bodyMarkdown: "b", tags: ["a"], confidence: "low",
  sourceTicketId: 12345, sourceTicketUrl: "https://acme.freshservice.com/a/tickets/12345",
};

const view = {
  callback_id: "kb_publish_submit",
  private_metadata: JSON.stringify({ draftId: "D1", channelId: "C1", threadTs: null, userId: "U1" }),
  state: {
    values: {
      title: { value: { value: "Edited title" } },
      summary: { value: { value: "Edited summary" } },
      body: { value: { value: "## edited" } },
      tags: { value: { value: "x, y" } },
      destinations: { value: { selected_options: [{ value: "freshservice" }, { value: "confluence" }] } },
    },
  },
};

Deno.test("runKbPublish publishes to both and posts URLs", async () => {
  const calls: string[] = [];
  const out = await runKbPublish({
    view,
    deps: {
      loadDraft: async () => ({ article: baseArticle, channelId: "C1", threadTs: null }),
      publishFreshservice: async (a) => { calls.push("fs:" + a.title); return "https://fs/a/9988"; },
      publishConfluence: async (a) => { calls.push("conf:" + a.title); return "https://conf/page/555"; },
      markPublished: async () => { calls.push("mark"); },
      postMessage: async (args) => { calls.push("msg:" + args.text); return { ok: true }; },
    },
  });
  assertEquals(out.error, undefined);
  assertEquals(calls[0], "fs:Edited title");
  assertEquals(calls[1], "conf:Edited title");
  assertEquals(calls[2], "mark");
  assertEquals(typeof calls[3], "string");
});

Deno.test("runKbPublish reports partial failure when Confluence fails", async () => {
  const out = await runKbPublish({
    view,
    deps: {
      loadDraft: async () => ({ article: baseArticle, channelId: "C1", threadTs: null }),
      publishFreshservice: async () => "https://fs/a/9988",
      publishConfluence: async () => { throw new Error("conf 500"); },
      markPublished: async () => {},
      postMessage: async () => ({ ok: true }),
    },
  });
  assertEquals(out.outputs?.partialFailure, true);
});
```

- [ ] **Step 2: Run test, expect failure**

Run: `deno test functions/kb_publish/handler_test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement `handler.ts`**

```typescript
import { readDraftModalSubmission } from "../kb_draft/modal.ts";
import type { Article } from "../kb_draft/types.ts";

export interface PublishDeps {
  loadDraft: (draftId: string) => Promise<{ article: Article; channelId: string; threadTs: string | null }>;
  publishFreshservice: (a: Article) => Promise<string>;
  publishConfluence: (a: Article) => Promise<string>;
  markPublished: (draftId: string, fsUrl: string | null, confUrl: string | null) => Promise<void>;
  postMessage: (args: { channel: string; thread_ts?: string; text: string }) => Promise<{ ok: boolean; error?: string }>;
}

export async function runKbPublish({ view, deps }: { view: Parameters<typeof readDraftModalSubmission>[0]; deps: PublishDeps }): Promise<{ outputs?: Record<string, unknown>; error?: string }> {
  const { ctx, edited, destinations } = readDraftModalSubmission(view);
  const draft = await deps.loadDraft(ctx.draftId);
  const merged: Article = {
    ...draft.article,
    title: edited.title,
    summary: edited.summary,
    bodyMarkdown: edited.bodyMarkdown,
    tags: edited.tags,
  };

  let fsUrl: string | null = null;
  let confUrl: string | null = null;
  const errors: string[] = [];

  if (destinations.freshservice) {
    try { fsUrl = await deps.publishFreshservice(merged); }
    catch (e) { errors.push(`Freshservice: ${(e as Error).message}`); }
  }
  if (destinations.confluence) {
    try { confUrl = await deps.publishConfluence(merged); }
    catch (e) { errors.push(`Confluence: ${(e as Error).message}`); }
  }

  await deps.markPublished(ctx.draftId, fsUrl, confUrl);

  const lines: string[] = [];
  if (fsUrl) lines.push(`Freshservice: ${fsUrl}`);
  if (confUrl) lines.push(`Confluence: ${confUrl}`);
  if (errors.length) lines.push(`Failed: ${errors.join("; ")} - retry with /kb-publish-retry ${ctx.draftId}`);
  const text = `*${merged.title}*\n${lines.join("\n")}`;

  await deps.postMessage({ channel: draft.channelId, thread_ts: draft.threadTs ?? undefined, text });
  return { outputs: { partialFailure: errors.length > 0 } };
}
```

- [ ] **Step 4: Wire view-submission handler into `kb_draft/handler.ts`**

In the `SlackFunction(...)` block at the bottom of `functions/kb_draft/handler.ts`, append:

```typescript
.addViewSubmissionHandler("kb_publish_submit", async ({ view, env, client }) => {
  const { runKbPublish } = await import("../kb_publish/handler.ts");
  const { publishToFreshservice } = await import("../kb_publish/publish_freshservice.ts");
  const { publishToConfluence } = await import("../kb_publish/publish_confluence.ts");
  const { DraftCacheDatastore } = await import("../../datastores/draft_cache.ts");

  return runKbPublish({
    view,
    deps: {
      loadDraft: async (draftId) => {
        const r = await client.apps.datastore.get({ datastore: DraftCacheDatastore.name, id: draftId });
        if (!r.ok || !r.item) throw new Error(`Draft ${draftId} not found`);
        return {
          article: JSON.parse(r.item.article_json),
          channelId: r.item.channel_id,
          threadTs: r.item.thread_ts || null,
        };
      },
      publishFreshservice: (a) => publishToFreshservice(a, {
        domain: env.FRESHSERVICE_DOMAIN,
        apiToken: env.FRESHSERVICE_API_TOKEN,
        folderId: Number(env.KB_FRESHSERVICE_FOLDER_ID),
      }),
      publishConfluence: (a) => publishToConfluence(a, {
        baseUrl: env.CONFLUENCE_BASE_URL,
        userEmail: env.CONFLUENCE_USER_EMAIL,
        apiToken: env.CONFLUENCE_API_TOKEN,
        spaceId: env.CONFLUENCE_SPACE_KEY,
        parentPageId: env.CONFLUENCE_PARENT_PAGE_ID,
      }),
      markPublished: async (draftId, fsUrl, confUrl) => {
        await client.apps.datastore.update({
          datastore: DraftCacheDatastore.name,
          item: {
            draft_id: draftId,
            published_freshservice_url: fsUrl ?? "",
            published_confluence_url: confUrl ?? "",
          },
        });
      },
      postMessage: (args) => client.chat.postMessage(args),
    },
  });
});
```

- [ ] **Step 5: Run tests, expect pass**

Run: `deno task test`
Expected: all tests pass.

- [ ] **Step 6: Commit**

```bash
git add functions/kb_publish/handler.ts functions/kb_publish/handler_test.ts functions/kb_draft/handler.ts
git commit -m "feat(kb_publish): publish to both destinations on view-submit and post URLs"
```

---

## Task 11: Workflow + slash command trigger for `/kb-draft`

**Files:**
- Create: `workflows/kb_draft_workflow.ts`
- Create: `triggers/kb_draft_command.ts`
- Modify: `manifest.ts` (register workflow)

- [ ] **Step 1: Create the workflow**

`workflows/kb_draft_workflow.ts`:

```typescript
import { DefineWorkflow, Schema } from "deno-slack-sdk/mod.ts";
import { KbDraftFunction } from "../functions/kb_draft/definition.ts";

export const KbDraftWorkflow = DefineWorkflow({
  callback_id: "kb_draft_workflow",
  title: "Draft KB from ticket",
  input_parameters: {
    properties: {
      ticket_id: { type: Schema.types.number },
      channel_id: { type: Schema.slack.types.channel_id },
      thread_ts: { type: Schema.types.string },
      user_id: { type: Schema.slack.types.user_id },
      interactivity: { type: Schema.slack.types.interactivity },
    },
    required: ["ticket_id", "channel_id", "user_id", "interactivity"],
  },
});

KbDraftWorkflow.addStep(KbDraftFunction, {
  ticket_id: KbDraftWorkflow.inputs.ticket_id,
  channel_id: KbDraftWorkflow.inputs.channel_id,
  thread_ts: KbDraftWorkflow.inputs.thread_ts,
  user_id: KbDraftWorkflow.inputs.user_id,
  interactivity: KbDraftWorkflow.inputs.interactivity,
});

export default KbDraftWorkflow;
```

- [ ] **Step 2: Create the slash command trigger**

`triggers/kb_draft_command.ts`:

```typescript
import { Trigger } from "deno-slack-sdk/types.ts";
import { TriggerContextData, TriggerTypes } from "deno-slack-api/mod.ts";
import KbDraftWorkflow from "../workflows/kb_draft_workflow.ts";

const trigger: Trigger<typeof KbDraftWorkflow.definition> = {
  type: TriggerTypes.Shortcut,
  name: "/kb-draft",
  description: "Draft a KB article from a Freshservice ticket id.",
  workflow: `#/workflows/${KbDraftWorkflow.definition.callback_id}`,
  inputs: {
    ticket_id: { value: 0 },             // user is prompted via OpenForm? See note below
    channel_id: { value: TriggerContextData.Shortcut.channel_id },
    user_id: { value: TriggerContextData.Shortcut.user_id },
    interactivity: { value: TriggerContextData.Shortcut.interactivity },
  },
};

export default trigger;
```

Slack slash commands on Run On Slack don't pass the raw command text directly to a function — the standard pattern is to run a workflow that uses `OpenForm` first to collect inputs (here, `ticket_id`), then invokes our function. Adjust by inserting an `OpenForm` step in the workflow that prompts for `ticket_id`, then chains into `KbDraftFunction`. Reference: deno-slack-sdk docs for `Schema.slack.functions.OpenForm`.

- [ ] **Step 3: Update workflow to prompt for `ticket_id` via OpenForm**

Replace `workflows/kb_draft_workflow.ts`:

```typescript
import { DefineWorkflow, Schema } from "deno-slack-sdk/mod.ts";
import { KbDraftFunction } from "../functions/kb_draft/definition.ts";

export const KbDraftWorkflow = DefineWorkflow({
  callback_id: "kb_draft_workflow",
  title: "Draft KB from ticket",
  input_parameters: {
    properties: {
      channel_id: { type: Schema.slack.types.channel_id },
      user_id: { type: Schema.slack.types.user_id },
      interactivity: { type: Schema.slack.types.interactivity },
    },
    required: ["channel_id", "user_id", "interactivity"],
  },
});

const form = KbDraftWorkflow.addStep(Schema.slack.functions.OpenForm, {
  title: "Draft KB from ticket",
  interactivity: KbDraftWorkflow.inputs.interactivity,
  submit_label: "Draft",
  fields: {
    elements: [{ name: "ticket_id", title: "Freshservice ticket ID", type: Schema.types.number }],
    required: ["ticket_id"],
  },
});

KbDraftWorkflow.addStep(KbDraftFunction, {
  ticket_id: form.outputs.fields.ticket_id,
  channel_id: KbDraftWorkflow.inputs.channel_id,
  user_id: KbDraftWorkflow.inputs.user_id,
  interactivity: form.outputs.interactivity,
});

export default KbDraftWorkflow;
```

- [ ] **Step 4: Register the workflow in `manifest.ts`**

Edit `manifest.ts`: import `KbDraftWorkflow` and add to `workflows` array:

```typescript
import KbDraftWorkflow from "./workflows/kb_draft_workflow.ts";
// ...
workflows: [KbDraftWorkflow],
```

- [ ] **Step 5: Commit**

```bash
git add workflows/kb_draft_workflow.ts triggers/kb_draft_command.ts manifest.ts
git commit -m "feat(workflow): /kb-draft workflow with OpenForm prompt for ticket id"
```

---

## Task 12: Duplicate detection before publish

**Files:**
- Create: `functions/kb_draft/duplicate_check.ts`
- Create: `functions/kb_draft/duplicate_check_test.ts`
- Modify: `functions/kb_draft/modal.ts` (add warning context block when dup found)
- Modify: `functions/kb_draft/handler.ts` (call duplicate check before opening modal)

- [ ] **Step 1: Write the failing test**

```typescript
import { assertEquals } from "std/assert/mod.ts";
import { findDuplicateBySourceTicket } from "./duplicate_check.ts";

Deno.test("findDuplicateBySourceTicket returns existing article URL", async () => {
  const stubFetch: typeof fetch = (url) => {
    const u = String(url);
    if (u.includes("/api/v2/solutions/articles/search?term=ticket+12345")) {
      return Promise.resolve(new Response(JSON.stringify({
        articles: [{ id: 7777, title: "Existing", description: "Source: ...ticket 12345..." }],
      }), { status: 200 }));
    }
    return Promise.resolve(new Response(JSON.stringify({ articles: [] }), { status: 200 }));
  };
  const url = await findDuplicateBySourceTicket(12345, {
    domain: "acme.freshservice.com", apiToken: "fake", fetchImpl: stubFetch,
  });
  assertEquals(url, "https://acme.freshservice.com/a/solutions/articles/7777");
});

Deno.test("findDuplicateBySourceTicket returns null when none", async () => {
  const stubFetch: typeof fetch = () =>
    Promise.resolve(new Response(JSON.stringify({ articles: [] }), { status: 200 }));
  const url = await findDuplicateBySourceTicket(99999, {
    domain: "acme.freshservice.com", apiToken: "fake", fetchImpl: stubFetch,
  });
  assertEquals(url, null);
});
```

- [ ] **Step 2: Run test, expect failure**

Run: `deno test functions/kb_draft/duplicate_check_test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement `duplicate_check.ts`**

```typescript
export interface DuplicateCheckDeps {
  domain: string;
  apiToken: string;
  fetchImpl?: typeof fetch;
}

export async function findDuplicateBySourceTicket(ticketId: number, deps: DuplicateCheckDeps): Promise<string | null> {
  const f = deps.fetchImpl ?? fetch;
  const url = `https://${deps.domain}/api/v2/solutions/articles/search?term=ticket+${ticketId}`;
  const res = await f(url, {
    headers: { Authorization: "Basic " + btoa(`${deps.apiToken}:X`), Accept: "application/json" },
  });
  if (!res.ok) return null; // dup-check is best-effort, never block publish on its failure
  const json = await res.json();
  const match = (json.articles ?? []).find((a: { description?: string }) =>
    a.description?.includes(`ticket ${ticketId}`) || a.description?.includes(`ticket #${ticketId}`)
  );
  return match ? `https://${deps.domain}/a/solutions/articles/${match.id}` : null;
}
```

- [ ] **Step 4: Surface the warning in the modal**

Modify `functions/kb_draft/modal.ts`: change `buildDraftModal` signature to accept an optional `dupUrl`:

```typescript
export function buildDraftModal(article: Article, ctx: ModalContext, dupUrl?: string | null): Record<string, unknown> {
  // ... unchanged setup ...
  const blocks: Array<Record<string, unknown>> = [];
  if (dupUrl) {
    blocks.push({
      type: "section",
      block_id: "dup_warning",
      text: { type: "mrkdwn", text: `:warning: An article already exists for this ticket: <${dupUrl}|view>. You can publish anyway as a v2.` },
    });
  }
  // ... then push existing blocks ...
}
```

(Apply the variant change to the existing implementation: insert the conditional block before the others.)

- [ ] **Step 5: Wire dup check into `kb_draft` handler**

In `runKbDraft`, add to `RunDeps`:
```typescript
findDuplicate?: (ticketId: number) => Promise<string | null>;
```
After `await deps.fetchTicket(...)`, call:
```typescript
const dupUrl = deps.findDuplicate ? await deps.findDuplicate(inputs.ticket_id) : null;
```
Pass `dupUrl` to `buildDraftModal`.

In the `SlackFunction` setup at the bottom, populate `findDuplicate`:
```typescript
findDuplicate: (id) => findDuplicateBySourceTicket(id, {
  domain: env.FRESHSERVICE_DOMAIN, apiToken: env.FRESHSERVICE_API_TOKEN,
}),
```

Update `handler_test.ts` so a no-op `findDuplicate` is passed (or asserted called).

- [ ] **Step 6: Run tests, expect pass**

Run: `deno task test`

- [ ] **Step 7: Commit**

```bash
git add functions/kb_draft/duplicate_check.ts functions/kb_draft/duplicate_check_test.ts functions/kb_draft/modal.ts functions/kb_draft/handler.ts functions/kb_draft/handler_test.ts
git commit -m "feat(dup): warn when existing Freshservice article already references the source ticket"
```

---

## Task 13: `/kb-publish-retry <draft-id>` command

**Files:**
- Create: `functions/kb_publish_retry/handler.ts`
- Create: `functions/kb_publish_retry/handler_test.ts`
- Create: `functions/kb_publish_retry/definition.ts`
- Create: `workflows/kb_publish_retry_workflow.ts`
- Create: `triggers/kb_publish_retry_command.ts`
- Modify: `manifest.ts`

- [ ] **Step 1: Define function**

`functions/kb_publish_retry/definition.ts`:

```typescript
import { DefineFunction, Schema } from "deno-slack-sdk/mod.ts";

export const KbPublishRetryFunction = DefineFunction({
  callback_id: "kb_publish_retry",
  title: "Retry KB publish for an unfinished draft",
  source_file: "functions/kb_publish_retry/handler.ts",
  input_parameters: {
    properties: {
      draft_id: { type: Schema.types.string },
      channel_id: { type: Schema.slack.types.channel_id },
      user_id: { type: Schema.slack.types.user_id },
    },
    required: ["draft_id", "channel_id", "user_id"],
  },
  output_parameters: { properties: {}, required: [] },
});
```

- [ ] **Step 2: Write the failing test**

`functions/kb_publish_retry/handler_test.ts`:

```typescript
import { assertEquals } from "std/assert/mod.ts";
import { runKbPublishRetry } from "./handler.ts";
import type { Article, DraftRecord } from "../kb_draft/types.ts";

const article: Article = {
  title: "T", summary: "s", bodyMarkdown: "b", tags: [], confidence: "low",
  sourceTicketId: 1, sourceTicketUrl: "https://acme.freshservice.com/a/tickets/1",
};

Deno.test("retry only retries destinations that previously failed", async () => {
  const calls: string[] = [];
  const draft: DraftRecord = {
    draftId: "D1", createdAt: "2026-04-27T00:00:00Z",
    channelId: "C1", threadTs: null, userId: "U1",
    article,
    publishedFreshserviceUrl: "https://fs/a/9988",   // succeeded last time
    publishedConfluenceUrl: null,                     // failed -> retry only this
  };
  const out = await runKbPublishRetry({
    inputs: { draft_id: "D1", channel_id: "C1", user_id: "U1" },
    deps: {
      loadDraft: async () => draft,
      publishFreshservice: async () => { calls.push("fs"); return "https://fs/a/9988"; },
      publishConfluence: async () => { calls.push("conf"); return "https://conf/page/555"; },
      markPublished: async () => { calls.push("mark"); },
      postMessage: async () => { calls.push("msg"); return { ok: true }; },
    },
  });
  assertEquals(out.error, undefined);
  assertEquals(calls, ["conf", "mark", "msg"]);
});
```

- [ ] **Step 3: Run test, expect failure**

Run: `deno test functions/kb_publish_retry/handler_test.ts`
Expected: FAIL.

- [ ] **Step 4: Implement `handler.ts`**

```typescript
import { SlackFunction } from "deno-slack-sdk/mod.ts";
import { KbPublishRetryFunction } from "./definition.ts";
import type { Article, DraftRecord } from "../kb_draft/types.ts";
import { publishToFreshservice } from "../kb_publish/publish_freshservice.ts";
import { publishToConfluence } from "../kb_publish/publish_confluence.ts";
import { DraftCacheDatastore } from "../../datastores/draft_cache.ts";

export interface RetryDeps {
  loadDraft: (id: string) => Promise<DraftRecord>;
  publishFreshservice: (a: Article) => Promise<string>;
  publishConfluence: (a: Article) => Promise<string>;
  markPublished: (id: string, fs: string | null, conf: string | null) => Promise<void>;
  postMessage: (args: { channel: string; thread_ts?: string; text: string }) => Promise<{ ok: boolean; error?: string }>;
}

export async function runKbPublishRetry({ inputs, deps }: {
  inputs: { draft_id: string; channel_id: string; user_id: string };
  deps: RetryDeps;
}): Promise<{ outputs?: Record<string, unknown>; error?: string }> {
  try {
    const d = await deps.loadDraft(inputs.draft_id);
    let fsUrl = d.publishedFreshserviceUrl;
    let confUrl = d.publishedConfluenceUrl;
    const errors: string[] = [];

    if (!fsUrl) {
      try { fsUrl = await deps.publishFreshservice(d.article); }
      catch (e) { errors.push(`Freshservice: ${(e as Error).message}`); }
    }
    if (!confUrl) {
      try { confUrl = await deps.publishConfluence(d.article); }
      catch (e) { errors.push(`Confluence: ${(e as Error).message}`); }
    }
    await deps.markPublished(inputs.draft_id, fsUrl, confUrl);

    const lines: string[] = [`*${d.article.title}* (retry)`];
    if (fsUrl) lines.push(`Freshservice: ${fsUrl}`);
    if (confUrl) lines.push(`Confluence: ${confUrl}`);
    if (errors.length) lines.push(`Still failing: ${errors.join("; ")}`);
    await deps.postMessage({ channel: d.channelId, thread_ts: d.threadTs ?? undefined, text: lines.join("\n") });

    return { outputs: {} };
  } catch (e) {
    return { error: (e as Error).message };
  }
}

export default SlackFunction(KbPublishRetryFunction, async ({ inputs, env, client }) => {
  return runKbPublishRetry({
    inputs,
    deps: {
      loadDraft: async (id) => {
        const r = await client.apps.datastore.get({ datastore: DraftCacheDatastore.name, id });
        if (!r.ok || !r.item) throw new Error(`Draft ${id} not found`);
        return {
          draftId: r.item.draft_id,
          createdAt: r.item.created_at,
          channelId: r.item.channel_id,
          threadTs: r.item.thread_ts || null,
          userId: r.item.user_id,
          article: JSON.parse(r.item.article_json),
          publishedFreshserviceUrl: r.item.published_freshservice_url || null,
          publishedConfluenceUrl: r.item.published_confluence_url || null,
        };
      },
      publishFreshservice: (a) => publishToFreshservice(a, {
        domain: env.FRESHSERVICE_DOMAIN, apiToken: env.FRESHSERVICE_API_TOKEN,
        folderId: Number(env.KB_FRESHSERVICE_FOLDER_ID),
      }),
      publishConfluence: (a) => publishToConfluence(a, {
        baseUrl: env.CONFLUENCE_BASE_URL, userEmail: env.CONFLUENCE_USER_EMAIL,
        apiToken: env.CONFLUENCE_API_TOKEN, spaceId: env.CONFLUENCE_SPACE_KEY,
        parentPageId: env.CONFLUENCE_PARENT_PAGE_ID,
      }),
      markPublished: async (id, fs, conf) => {
        await client.apps.datastore.update({
          datastore: DraftCacheDatastore.name,
          item: {
            draft_id: id,
            published_freshservice_url: fs ?? "",
            published_confluence_url: conf ?? "",
          },
        });
      },
      postMessage: (args) => client.chat.postMessage(args),
    },
  });
});
```

- [ ] **Step 5: Add workflow + trigger**

`workflows/kb_publish_retry_workflow.ts`:

```typescript
import { DefineWorkflow, Schema } from "deno-slack-sdk/mod.ts";
import { KbPublishRetryFunction } from "../functions/kb_publish_retry/definition.ts";

export const KbPublishRetryWorkflow = DefineWorkflow({
  callback_id: "kb_publish_retry_workflow",
  title: "Retry KB publish",
  input_parameters: {
    properties: {
      channel_id: { type: Schema.slack.types.channel_id },
      user_id: { type: Schema.slack.types.user_id },
      interactivity: { type: Schema.slack.types.interactivity },
    },
    required: ["channel_id", "user_id", "interactivity"],
  },
});

const form = KbPublishRetryWorkflow.addStep(Schema.slack.functions.OpenForm, {
  title: "Retry publish",
  interactivity: KbPublishRetryWorkflow.inputs.interactivity,
  submit_label: "Retry",
  fields: {
    elements: [{ name: "draft_id", title: "Draft ID", type: Schema.types.string }],
    required: ["draft_id"],
  },
});

KbPublishRetryWorkflow.addStep(KbPublishRetryFunction, {
  draft_id: form.outputs.fields.draft_id,
  channel_id: KbPublishRetryWorkflow.inputs.channel_id,
  user_id: KbPublishRetryWorkflow.inputs.user_id,
});

export default KbPublishRetryWorkflow;
```

`triggers/kb_publish_retry_command.ts`:

```typescript
import { Trigger } from "deno-slack-sdk/types.ts";
import { TriggerContextData, TriggerTypes } from "deno-slack-api/mod.ts";
import KbPublishRetryWorkflow from "../workflows/kb_publish_retry_workflow.ts";

const trigger: Trigger<typeof KbPublishRetryWorkflow.definition> = {
  type: TriggerTypes.Shortcut,
  name: "/kb-publish-retry",
  description: "Retry a failed KB publish.",
  workflow: `#/workflows/${KbPublishRetryWorkflow.definition.callback_id}`,
  inputs: {
    channel_id: { value: TriggerContextData.Shortcut.channel_id },
    user_id: { value: TriggerContextData.Shortcut.user_id },
    interactivity: { value: TriggerContextData.Shortcut.interactivity },
  },
};

export default trigger;
```

In `manifest.ts`: add `KbPublishRetryFunction` to `functions` and `KbPublishRetryWorkflow` to `workflows`.

- [ ] **Step 6: Run tests, expect pass**

Run: `deno task test`

- [ ] **Step 7: Commit**

```bash
git add functions/kb_publish_retry/* workflows/kb_publish_retry_workflow.ts triggers/kb_publish_retry_command.ts manifest.ts
git commit -m "feat(retry): /kb-publish-retry resumes failed destinations only"
```

---

## Task 14: Anthropic-failure fallback in `kb_draft`

**Files:**
- Modify: `functions/kb_draft/handler.ts`
- Modify: `functions/kb_draft/handler_test.ts`

Spec line: when the Anthropic call fails after one retry, open the modal anyway with raw `TicketContext` summary in the body field so the trigger isn't lost.

- [ ] **Step 1: Add the failing test**

Add to `handler_test.ts`:

```typescript
Deno.test("runKbDraft falls back to ticket summary if drafting fails", async () => {
  const ctx = { id: 1, subject: "S", requesterName: "", requesterEmail: "", description: "D", conversation: [], resolutionNotes: "R", tags: [], category: "", sourceUrl: "u" };
  let modalArticle: { title: string; bodyMarkdown: string } | null = null;
  await runKbDraft({
    inputs: { ticket_id: 1, channel_id: "C1", thread_ts: "", user_id: "U1", interactivity: { interactivity_pointer: "t" } },
    deps: {
      fetchTicket: async () => ctx,
      draftArticle: async () => { throw new Error("anthropic 500"); },
      saveDraft: async (rec) => { modalArticle = rec.article; },
      openView: async () => ({ ok: true }),
      now: () => "z",
      ulid: () => "01HXFALLBACK0000000000000",
    },
  });
  assertEquals(modalArticle!.title, "[Draft failed] S");
  assertEquals(modalArticle!.bodyMarkdown.includes("D"), true);
  assertEquals(modalArticle!.bodyMarkdown.includes("R"), true);
});
```

- [ ] **Step 2: Run test, expect failure**

Run: `deno test functions/kb_draft/handler_test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement fallback**

In `runKbDraft`, replace the `draftArticle` call with:

```typescript
let article: Article;
try {
  article = await deps.draftArticle(ctx);
} catch (_e) {
  article = {
    title: `[Draft failed] ${ctx.subject}`,
    summary: "Drafting failed. Edit this manually.",
    bodyMarkdown: `## Description\n${ctx.description}\n\n## Resolution notes\n${ctx.resolutionNotes}`,
    tags: ctx.tags,
    confidence: "low",
    sourceTicketId: ctx.id,
    sourceTicketUrl: ctx.sourceUrl,
  };
}
```

- [ ] **Step 4: Run tests, expect pass**

Run: `deno task test`

- [ ] **Step 5: Commit**

```bash
git add functions/kb_draft/handler.ts functions/kb_draft/handler_test.ts
git commit -m "feat(kb_draft): fall back to manual draft if Anthropic API fails"
```

---

## Task 15: `.env.example`, README finishing touches, deploy + smoke

**Files:**
- Create: `.env.example`
- Modify: `README.md`

- [ ] **Step 1: Create `.env.example`**

```
FRESHSERVICE_DOMAIN=acme.freshservice.com
FRESHSERVICE_API_TOKEN=
ANTHROPIC_API_KEY=
CONFLUENCE_BASE_URL=https://acme.atlassian.net
CONFLUENCE_API_TOKEN=
CONFLUENCE_USER_EMAIL=kb-bot@acme.com
CONFLUENCE_SPACE_KEY=
CONFLUENCE_PARENT_PAGE_ID=
KB_FRESHSERVICE_FOLDER_ID=
```

- [ ] **Step 2: Expand README with deploy + smoke runbook**

Append to `README.md`:

```markdown
## Deploy

1. `slack login`
2. Set environment variables in the deployed app:
   `slack env add FRESHSERVICE_API_TOKEN ...` (repeat for each var in `.env.example`)
3. `slack deploy`
4. `slack trigger create --trigger-def triggers/kb_draft_command.ts`
5. `slack trigger create --trigger-def triggers/kb_publish_retry_command.ts`
6. In Slack, run `/kb-draft` in `#team-kb`. The form prompts for a ticket id.

## Smoke test

1. Pick a real, recently-resolved Freshservice ticket from the test/sandbox folder.
2. Run `/kb-draft` and enter the ticket id.
3. Verify the modal opens with a populated draft.
4. Submit with both destinations checked.
5. Confirm the thread receives a message containing both URLs.
6. Open both URLs and confirm the article rendered.
7. Delete the article from both destinations after the smoke run.

## Failure runbook

- *"Ticket X not found"*: API token lacks read or the ID is wrong.
- *"Freshservice publish failed 401"*: agent role cannot write to Solutions in `KB_FRESHSERVICE_FOLDER_ID`.
- *"Confluence publish failed 401"*: API token revoked or `CONFLUENCE_USER_EMAIL` does not match the token owner.
- *Modal opens but body is `[Draft failed] ...`*: Anthropic call failed; check the deploy log for the upstream error.
- *Partial success*: re-run with `/kb-publish-retry <draft-id>` (id is in the failing message).
```

- [ ] **Step 3: Run full test suite + lint + fmt**

Run:
```bash
deno fmt
deno lint
deno task test
```
Expected: all green.

- [ ] **Step 4: Deploy and smoke (manual)**

Follow the README "Deploy" and "Smoke test" sections against a sandbox Freshservice folder and a `KB - Test` Confluence parent. Delete artifacts when done.

- [ ] **Step 5: Final commit**

```bash
git add .env.example README.md
git commit -m "docs: finalize .env.example, deploy + smoke runbooks"
```

---

## Self-review checklist (run before handoff)

- [ ] Every spec section maps to at least one task: problem (Task 1-15), Phase 1 architecture (Task 1, 8, 9, 11), trigger and audience (Task 11), all six components (Tasks 3-7, 9), data flow (Tasks 9, 10), configuration (Tasks 1, 8, 15), error handling rows (ticket-not-found Task 3; API timeouts implicit in stub-tests; partial-success Task 10; user dismissal — handled by Slack's modal close; duplicate Task 12; token errors surfaced via thrown messages everywhere), testing strategy (unit tests in every functional task; manual smoke Task 15), setup prerequisites (Task 15 README + `.env.example`).
- [ ] No placeholders remain.
- [ ] Type names consistent across tasks (`TicketContext`, `Article`, `DraftRecord`, `Confidence`).
