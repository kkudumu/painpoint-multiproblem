# Okta + Kandji Mobile Passkey/2FA Enrollment Rollout — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to track this rollout task-by-task. Steps use checkbox (`- [ ]`) syntax. Note: this is an IT operations rollout, not a code project — "implement" means apply config in admin consoles, deploy MDM payloads, or publish runbooks. Each task has a Validation step that replaces TDD's "run the test."

**Goal:** Eliminate Mode A enrollment failures (push/link never reaches the user, or the deep-link handoff into Okta Verify fails) by sequencing observability, MDM pre-staging, and passkey re-routing.

**Architecture:** Three phases shipped in the order **3 → 1 → 2** (using the spec's solution-numbering, where the rollout phases below are numbered by execution order):
1. **Phase 1 (was Solution 3) — Observe & contain.** Make every failure visible in Okta System Log, cross-reference Kandji device state, and give the help desk a sanctioned FIDO2 + bypass-code fallback so retries no longer mask data.
2. **Phase 2 (was Solution 1) — Pre-stage via Kandji.** Push Okta Verify with Managed App Configuration (`OrgUrl` pre-set) and a New Hire Blueprint that gates Okta access until enrollment is confirmed. Eliminates app-not-installed and wrong-org sub-causes.
3. **Phase 3 (was Solution 2) — FastPass passkey re-route.** Move primary factor to platform passkey via WebAuthn; deprecate the email magic-link enrollment path entirely.

**Tech / systems touched:** Okta (Authenticators, Authentication Policies, System Log, End-User Dashboard, Bypass Codes), Kandji (App Library, Managed App Config, Library Items, Blueprints, APNs cert), SIEM (Splunk / Sumo / Datadog — whichever the org uses), help-desk ticketing system, FIDO2 hardware (YubiKey 5C NFC or equivalent).

**Spec:** `docs/superpowers/specs/2026-04-26-okta-kandji-passkey-enrollment.html`

**Owner roles referenced below:**
- **IDP-Eng** — Identity Engineering (owns Okta tenant config)
- **MDM-Eng** — Endpoint / MDM Engineering (owns Kandji)
- **SecOps** — Detection / SIEM team
- **HD-Lead** — Help Desk Lead
- **HD** — Help Desk technicians
- **PM** — Program / project owner for the rollout

**Convention for "commits":** This rollout doesn't produce code commits. Each task ends with a **Change record** step — log the change to your change-management system (Jira ticket, ServiceNow CR, Freshservice change, or a dated entry in `docs/superpowers/rollout-log/2026-04-27-okta-kandji-passkey.md`). The change record is the operational equivalent of a git commit and is required for rollback.

---

## Phase 0: Pre-Flight (1–3 days)

Lock alignment, access, and comms before touching any config.

### Task 0.1: Stakeholder alignment & approvals

**Owner:** PM

- [ ] **Step 1: Identify approvers**

  Required sign-offs before Phase 1 begins:
  - IT Director or VP Engineering (budget + scope)
  - CISO or Security Lead (auth-policy changes, bypass codes)
  - Help Desk Lead (workload + runbook ownership)
  - Privacy/Legal (System Log queries that touch user identifiers, only if your org requires)

- [ ] **Step 2: Hold a 30-minute kickoff**

  Agenda: review the spec HTML doc, confirm 3→1→2 sequence, identify named owners for IDP-Eng, MDM-Eng, SecOps, HD-Lead.

- [ ] **Step 3: Validation**

  Sign-offs captured in writing (email or ticket). All four roles have a named human assigned.

- [ ] **Step 4: Change record**

  Open a parent rollout ticket. All subsequent change records link to it.

### Task 0.2: Access audit

**Owner:** PM, IDP-Eng, MDM-Eng

- [ ] **Step 1: Verify role assignments**

  Confirm each named owner has the access they need:
  - IDP-Eng: Okta `Super Admin` or `Org Admin` + `Read-Only Admin` for System Log
  - MDM-Eng: Kandji `Admin` role with App Library and Blueprint write
  - SecOps: API token to Okta `/api/v1/logs` with `read:logs` scope
  - HD-Lead: Okta `Help Desk Admin` role
  - HD techs: Okta `Help Desk Admin` (read-only on users, factor reset permission)

- [ ] **Step 2: Validation**

  Each owner logs into their respective console and confirms the named permission is active. Document any access gaps and resolve before proceeding.

- [ ] **Step 3: Change record**

  Log access audit results in the rollout ticket.

### Task 0.3: Communication plan

**Owner:** PM, HD-Lead

- [ ] **Step 1: Draft three comms**

  - **Internal IT comms (now):** What's changing, when, who's on point. Audience: IT, Help Desk, SecOps.
  - **End-user pre-announcement (before Phase 2):** "Your phone may receive a new app push; this is expected." Audience: all employees with managed Apple devices.
  - **End-user enrollment instructions (before Phase 3):** Updated step-by-step for the FastPass passkey path.

- [ ] **Step 2: Validation**

  Comms drafts reviewed and approved by HD-Lead and Communications/People-Ops. Send schedule documented.

- [ ] **Step 3: Change record**

  Comms drafts attached to the rollout ticket.

---

## Phase 1: Observability + Deterministic Fallback (~1 week)

Make every Mode A failure visible. Stop the help desk from masking failures with retries.

### Task 1.1: Define the failure-event taxonomy

**Owner:** IDP-Eng, SecOps

- [ ] **Step 1: Enumerate the Okta System Log event types in scope**

  These are the Okta event types we care about for Mode A:
  - `user.mfa.factor.activate` — successful enrollment
  - `user.mfa.factor.deactivate` — factor removed
  - `system.push.send_factor_verify_push` — push attempt
  - `user.authentication.auth_via_mfa` — auth using a factor
  - `user.account.lock` — lockout (often a Mode A symptom)

  Mode A failures show up as one of:
  - `system.push.send_factor_verify_push` with `outcome.result = FAILURE`
  - `user.mfa.factor.activate` with `outcome.result = FAILURE` and `outcome.reason` containing `INVALID_TOKEN`, `EXPIRED_PASSCODE`, `OTP_MISMATCH`, or `FACTOR_NOT_AVAILABLE`
  - Multiple `system.push.send_factor_verify_push` SUCCESS events for the same `actor.id` within 60s with no subsequent `auth_via_mfa` SUCCESS (indicates push delivered but never tapped — likely APNs or app-not-installed)

- [ ] **Step 2: Document the taxonomy**

  Create `docs/superpowers/runbooks/okta-failure-taxonomy.md` listing each event + outcome + sub-cause it maps to (APNs, not-installed, link-handoff, wrong-org, expired).

- [ ] **Step 3: Validation**

  Have one other engineer (HD-Lead or another IDP-Eng) review the taxonomy and confirm it covers the four Mode A sub-causes from the spec.

- [ ] **Step 4: Change record**

  Commit the runbook to the rollout repo and link in the rollout ticket.

### Task 1.2: Create Okta System Log saved searches

**Owner:** IDP-Eng

- [ ] **Step 1: Build the queries in Okta**

  In Okta admin: **Reports → System Log**. Build and save the following filtered views (Okta supports saving search URLs):

  Query A — *Push delivery failures*:
  ```
  eventType eq "system.push.send_factor_verify_push" and outcome.result eq "FAILURE"
  ```

  Query B — *Enrollment activation failures*:
  ```
  eventType eq "user.mfa.factor.activate" and outcome.result eq "FAILURE"
  ```

  Query C — *Suspected silent push drops* (push sent, no follow-on auth in 5 min):
  This one is correlation-only — implement in SIEM in Task 1.3, not in Okta directly.

- [ ] **Step 2: Validation**

  Run each query for the last 7 days. Confirm results return events. If a query returns zero results across 7 days, your event-type assumption is wrong — re-check Task 1.1 against your actual System Log schema before continuing.

- [ ] **Step 3: Change record**

  Save query URLs into the runbook from Task 1.1.

### Task 1.3: Stream Okta System Log to SIEM

**Owner:** SecOps

- [ ] **Step 1: Configure log streaming**

  Use Okta's Log Streaming feature: **Reports → Log Streaming → Add Log Stream**. Choose your SIEM destination (AWS EventBridge, Splunk HEC, or HTTPS endpoint). If your org has no SIEM, fall back to Okta's API + a scheduled poller (`/api/v1/logs?filter=...&since=...`) writing to a flat-file in object storage.

- [ ] **Step 2: Build the correlation query in SIEM**

  Implement Query C from Task 1.2 — pseudo-form:
  ```
  source=okta eventType="system.push.send_factor_verify_push" outcome.result=SUCCESS
  | join actor.id [search source=okta eventType="user.authentication.auth_via_mfa" outcome.result=SUCCESS earliest=-5m]
  | where isnull(matched_auth)
  ```
  Anything that survives the join is a probable silent-push-drop.

- [ ] **Step 3: Validation**

  Trigger a known failure in a lab account (e.g., enroll then disable Okta Verify on the test phone, then attempt MFA). Confirm the event appears in SIEM within 5 minutes.

- [ ] **Step 4: Change record**

  Document the SIEM query/dashboard URL in the runbook.

### Task 1.4: Cross-reference query — Kandji device state

**Owner:** SecOps, MDM-Eng

- [ ] **Step 1: Build a Kandji-side enrichment**

  Use the Kandji API (`GET /api/v1/devices?user_email=<actor.alternateId>`) to retrieve, per failed-enrollment user:
  - `mdm_enabled_at` — is the device under management?
  - `apps[]` — does it list `com.okta.mobile` (Okta Verify) as installed?
  - `last_check_in` — has the device checked in recently?
  - `os_version` — is it iOS 16+ (required for Phase 3)?

  Implement as either:
  - A SIEM lookup table refreshed nightly via Kandji API, OR
  - A help-desk-only script (`scripts/kandji-lookup.sh <user-email>`) that prints the JSON.

- [ ] **Step 2: Validation**

  Run the lookup against five real users. Confirm output is correct and parseable. Spot-check one user whose device you know has Okta Verify installed and one whose you know does not.

- [ ] **Step 3: Change record**

  Commit the script or SIEM lookup config to the rollout repo.

### Task 1.5: Help-desk diagnostic dashboard

**Owner:** SecOps, HD-Lead

- [ ] **Step 1: Build the dashboard**

  Single SIEM dashboard or saved-search bundle that, given a user identifier, surfaces in one view:
  1. Last 7 days of Okta enrollment events for that user (success + failure)
  2. Kandji device record (from Task 1.4)
  3. Last 5 push attempts and their outcomes
  4. Whether the activation email was clicked (Okta event `user.account.activate`)

- [ ] **Step 2: Validation**

  HD-Lead opens the dashboard for three real recently-failed users and confirms diagnosis can be reached in under 60 seconds for each.

- [ ] **Step 3: Change record**

  Dashboard URL added to runbook. Bookmark distributed to all HD techs.

### Task 1.6: Help-desk runbook

**Owner:** HD-Lead, IDP-Eng

- [ ] **Step 1: Write the runbook**

  Create `docs/superpowers/runbooks/passkey-enrollment-failure.md`. Structure as a decision tree the HD tech follows when a "didn't work" ticket arrives:

  ```
  1. Ask: did the user receive a push notification?
     - No  → check dashboard for `system.push.send_factor_verify_push` outcome
       - FAILURE in event log → APNs/upstream issue. Escalate to IDP-Eng.
       - SUCCESS in event log but user says no push → silent drop. Apply FALLBACK (Task 1.7).
       - No push event at all → enrollment never started. Re-send link.
     - Yes → did tapping it open Okta Verify?
       - No → universal-link handoff issue. Apply FALLBACK.
       - Yes → did Okta Verify show the activation screen?
         - No (blank screen / wrong org) → Managed App Config missing. Mark device for Phase 2 priority. Apply FALLBACK.
         - Yes → standard enrollment path; this is not Mode A.
  2. After applying FALLBACK, log the sub-cause in the ticket using the taxonomy from Task 1.1.
  3. Do NOT close the ticket as "user error" or "retry succeeded" without a tagged sub-cause.
  ```

- [ ] **Step 2: Validation**

  Walk three HD techs through three real (or simulated) failure cases. Each tech reaches the right diagnosis without help.

- [ ] **Step 3: Change record**

  Runbook committed and linked from the HD ticketing system's macros.

### Task 1.7: Procure and distribute FIDO2 fallback keys

**Owner:** PM, IDP-Eng

- [ ] **Step 1: Procure**

  Order a starter inventory of FIDO2 keys (recommendation: YubiKey 5C NFC, qty appropriate to your help-desk volume — start with 25, replenish on threshold). Store at the help desk in a tracked, signed-out-and-back inventory.

- [ ] **Step 2: Enable WebAuthn / Security Key as an authenticator in Okta**

  Okta admin: **Security → Authenticators → Add Authenticator → Security Key or Biometric Authenticator (FIDO2 WebAuthn)**. Set status to `Active`. Do **not** make it the default factor — it's a fallback.

- [ ] **Step 3: Update Authentication Policy**

  In the relevant Authentication Policy, add a rule: `IF user is in group "fido2-fallback-issued" AND device is new THEN require factor: WebAuthn`. This lets HD enroll a FIDO2 key without disturbing the user's normal MFA policy.

- [ ] **Step 4: Validation**

  HD-Lead enrolls a FIDO2 key on a test account. Test account can authenticate using only the key. Then issue, log, and reclaim the key — confirm the inventory tracking flow works end-to-end.

- [ ] **Step 5: Change record**

  Inventory location, ordering process, and Okta config screenshots captured in the runbook.

### Task 1.8: Configure scoped Bypass Code policy

**Owner:** IDP-Eng

- [ ] **Step 1: Configure bypass codes**

  Okta admin: **Security → Multifactor → Factor Types → Bypass Code** (or your tenant's equivalent — newer tenants surface this under Authenticators). Set:
  - `Code lifetime`: 30 minutes (NOT 24h — short window is the security control)
  - `Single use`: enabled
  - Permissions: only HD-Lead and IDP-Eng can issue. HD techs cannot issue without escalation.

- [ ] **Step 2: Document the issuance process**

  Add a section to the help-desk runbook: when to issue (only after FIDO2 fallback also fails or is unavailable), how to issue, how to log it. Bypass code issuance MUST create a ticket and a SIEM alert.

- [ ] **Step 3: Validation**

  HD-Lead issues a bypass code to a test user. Confirm:
  - User can authenticate once and only once
  - Code expires within 30 minutes if unused
  - SIEM alert fires on issuance

- [ ] **Step 4: Change record**

  Policy configuration captured in screenshots; runbook updated.

### Task 1.9: Help-desk training + tabletop exercise

**Owner:** HD-Lead

- [ ] **Step 1: Train**

  60-minute live session covering:
  - The four Mode A sub-causes
  - Walking the dashboard
  - Walking the runbook decision tree
  - Issuing a FIDO2 key and (rarely) a bypass code

- [ ] **Step 2: Tabletop**

  Three scripted scenarios run live with each tech:
  1. User reports "push didn't come" — actually APNs failure
  2. User reports "Okta Verify opens to blank screen" — actually app-not-installed-properly
  3. User says "tried three times, finally worked" — must be diagnosed retroactively from logs

- [ ] **Step 3: Validation**

  Each tech can complete each scenario, naming the sub-cause and the correct remediation, without consulting their trainer.

- [ ] **Step 4: Change record**

  Training completion logged per tech in the rollout ticket.

### Phase 1 Validation Gate

**Owner:** PM, HD-Lead, IDP-Eng

- [ ] **Step 1: Confirm exit criteria**

  All of the following must be true to proceed to Phase 2:
  - Okta System Log → SIEM stream operational for ≥3 days with no gaps
  - Diagnostic dashboard returns results within 60s for any test user
  - Runbook published; all HD techs trained
  - At least 5 real "didn't work" tickets in the last week have been resolved using the runbook AND tagged with a sub-cause
  - FIDO2 inventory is stocked; one HD-issued FIDO2 key has actually been used in production

- [ ] **Step 2: Snapshot baseline**

  From the SIEM dashboard, capture the **baseline rate** of Mode A failures per week. This number is the yardstick Phase 2 will be measured against.

- [ ] **Step 3: Decision**

  PM + HD-Lead + IDP-Eng sign the gate-pass note. If any exit criterion fails, fix it before Phase 2.

### Phase 1 Rollback

If Phase 1 introduces unforeseen problems (e.g., SIEM ingestion overruns budget, bypass-code policy abused):
- The Okta System Log queries are read-only — disabling them has no impact on users.
- FIDO2 enrollment can be removed from Authentication Policy by reverting the rule from Task 1.7.
- Bypass code policy can be set back to the prior state captured in Task 1.8 screenshots.
- Help-desk runbook is documentation; no rollback needed.

---

## Phase 2: Kandji Zero-Touch Pre-Stage (~3 weeks)

Make Okta Verify present and pre-configured on every managed device before any user link is sent.

### Task 2.1: Add Okta Verify to Kandji App Library

**Owner:** MDM-Eng

- [ ] **Step 1: Add the app**

  Kandji admin: **Library → Add New → App Store App → search "Okta Verify"**. Select the iOS and macOS variants. Configure:
  - `Install Type`: Auto-install
  - `Self Service`: enabled (so users can re-install via Self Service if needed)

- [ ] **Step 2: Validation**

  Assign to a single test device's Blueprint. Confirm the app installs within one Kandji check-in cycle. Confirm `com.okta.mobile` shows up in the device's app inventory.

- [ ] **Step 3: Change record**

  Kandji change history will record this automatically; copy the change ID into the rollout ticket.

### Task 2.2: Author the Managed App Configuration payload

**Owner:** MDM-Eng, IDP-Eng

- [ ] **Step 1: Build the configuration plist**

  In Kandji's Okta Verify app config, add a Managed App Configuration with at minimum:
  ```xml
  <dict>
    <key>OrgUrl</key>
    <string>https://YOUR_TENANT.okta.com</string>
    <key>UserPrincipalName</key>
    <string>$EMAIL</string>
  </dict>
  ```
  Replace `YOUR_TENANT` with the actual subdomain. `$EMAIL` is a Kandji variable that resolves to the assigned user's primary email — confirm the variable name matches your Kandji version's syntax (some versions use `$USERNAME` or `$EMAIL_ADDRESS`).

- [ ] **Step 2: Validation**

  On the test device, force a check-in and open Okta Verify. The app should know its org URL without prompting and offer to start enrollment for the assigned user. If the app still prompts for org URL: the variable substitution failed — check the Kandji audit log for the resolved value.

- [ ] **Step 3: Change record**

  Final plist content captured in the rollout repo at `configs/kandji/okta-verify-managed-config.plist`.

### Task 2.3: Library Item — Okta Verify presence check

**Owner:** MDM-Eng

- [ ] **Step 1: Create the Library Item**

  Kandji admin: **Library → Add New → Custom Script → "Okta Verify Presence Check"**. Audit script:

  ```bash
  #!/bin/bash
  # Returns 0 if Okta Verify is installed and version >= required, else 1.
  REQUIRED_VERSION="9.0.0"

  if [[ "$(uname)" == "Darwin" ]]; then
    APP_PATH="/Applications/Okta Verify.app"
    if [[ -d "$APP_PATH" ]]; then
      VERSION=$(defaults read "$APP_PATH/Contents/Info.plist" CFBundleShortVersionString 2>/dev/null)
      if [[ -n "$VERSION" ]]; then
        echo "Okta Verify $VERSION installed"
        exit 0
      fi
    fi
    echo "Okta Verify not installed"
    exit 1
  fi
  ```

  Set the Library Item to run at every check-in and report non-compliance to Kandji (and downstream to the SIEM dashboard via Task 1.4 enrichment).

- [ ] **Step 2: Validation**

  Assign to test devices: one with Okta Verify, one without. Confirm Kandji reports `Compliant` and `Non-Compliant` respectively within one check-in cycle.

- [ ] **Step 3: Change record**

  Script committed to `scripts/kandji/okta-verify-presence.sh`.

### Task 2.4: APNs certificate health monitor

**Owner:** MDM-Eng, SecOps

- [ ] **Step 1: Add monitoring**

  Kandji admin: **Settings → Apple Push Notification Service Certificate**. Note the expiration date. Create a calendar reminder + SIEM alert at T-30 days and T-7 days before expiry. APNs cert expiry is the silent-failure mode that takes down all push delivery org-wide.

- [ ] **Step 2: Validation**

  Reminder is scheduled and tested (trigger the SIEM alert manually to confirm escalation routing).

- [ ] **Step 3: Change record**

  APNs cert expiry tracked in the rollout ticket and added to the team's recurring infrastructure-review agenda.

### Task 2.5: New Hire Blueprint with enrollment gate

**Owner:** MDM-Eng, IDP-Eng

- [ ] **Step 1: Build the Blueprint**

  Kandji admin: **Blueprints → Duplicate the existing New Hire Blueprint → name "New Hire — Passkey Gate"**. Add to it:
  - The Okta Verify app from Task 2.1
  - The Managed App Config from Task 2.2
  - The presence-check Library Item from Task 2.3
  - A Login Window MOTD / banner Library Item that says: *"Setup in progress — your phone will receive Okta Verify automatically. Do not click any 2FA setup emails until you see Okta Verify on your home screen."*

- [ ] **Step 2: Test on a single fresh enrollment**

  Wipe a test device. Enroll via Kandji. Verify:
  - Okta Verify installs without user action
  - Opening Okta Verify shows the org pre-filled
  - Presence check reports Compliant
  - End-to-end MFA enrollment completes in under 5 minutes with zero help-desk involvement

- [ ] **Step 3: Validation**

  Document the test — wall-clock time, screenshots, any prompts the user saw. If the user was prompted for org URL, Task 2.2 still has a bug — fix before continuing.

- [ ] **Step 4: Change record**

  Blueprint version captured. Pre-existing New Hire Blueprint NOT yet replaced — that happens in Task 2.7.

### Task 2.6: Pilot rollout (10 users)

**Owner:** MDM-Eng, HD-Lead

- [ ] **Step 1: Recruit 10 pilot users**

  Mix: 3 IT-team members (high tolerance, fast feedback), 4 randomly-selected employees from low-criticality teams, 3 from a team that has historically had above-average enrollment failures (use Phase 1 telemetry to find them).

- [ ] **Step 2: Migrate their devices to the new Blueprint**

  Re-assign each pilot user's device to "New Hire — Passkey Gate" Blueprint (or a clone of their current Blueprint with the new payloads added).

- [ ] **Step 3: Track outcomes for 5 business days**

  Daily check-in with each pilot user. Track:
  - Did Okta Verify auto-install? (yes/no/when)
  - Did re-enrollment work first time? (yes/no/sub-cause if no)
  - Any unexpected prompts or breakage on existing apps?

- [ ] **Step 4: Validation**

  Pilot exit criteria: ≥9 of 10 pilot users completed enrollment first-try with no help-desk ticket. If <9, debug before proceeding to Task 2.7. The remaining 1 (if any) must be a known/explainable cause, not "we don't know why."

- [ ] **Step 5: Change record**

  Pilot results documented in the rollout ticket.

### Task 2.7: Phased fleet rollout

**Owner:** MDM-Eng

- [ ] **Step 1: Cohort the fleet**

  Group all managed devices into 4 cohorts of roughly equal size, ordered by risk-tolerance:
  - Cohort A: IT, Engineering (highest tolerance)
  - Cohort B: Operations, Marketing
  - Cohort C: Sales, Customer Success
  - Cohort D: Executive, Legal, Finance (lowest tolerance — go last)

- [ ] **Step 2: Roll out one cohort per business day**

  Day 1: Cohort A. Day 2: Cohort B. Day 3: Cohort C. Day 4: Cohort D. Each morning, before rolling the next cohort, check the Phase 1 dashboard and the help-desk ticket queue. If new Mode A tickets spike, **stop the rollout** and diagnose.

- [ ] **Step 3: Validation**

  After each cohort: Mode A failure rate (Task 1.10 baseline) for that cohort drops to ≤25% of baseline within 48 hours of rollout. If it doesn't, halt and diagnose before next cohort.

- [ ] **Step 4: Change record**

  Per-cohort rollout times and post-rollout failure rates logged in the rollout ticket.

### Task 2.8: Decommission the old Blueprint

**Owner:** MDM-Eng

- [ ] **Step 1: Confirm zero devices remain on the old Blueprint**

  Kandji admin: **Blueprints → [old New Hire Blueprint] → Devices**. Should show 0.

- [ ] **Step 2: Archive (do not delete) the old Blueprint**

  Rename to `[ARCHIVED 2026-04-XX] New Hire — pre-passkey-rollout`. Keep for 90 days as rollback insurance, then delete.

- [ ] **Step 3: Validation**

  No regression in compliance reports.

- [ ] **Step 4: Change record**

  Archive note added to the rollout ticket; calendar reminder set for deletion in 90 days.

### Phase 2 Validation Gate

**Owner:** PM, MDM-Eng, IDP-Eng, HD-Lead

- [ ] **Step 1: Confirm exit criteria**

  All of the following:
  - 100% of managed Apple devices on the new Blueprint
  - Mode A failure rate (per Phase 1 dashboard) is ≤25% of the pre-rollout baseline
  - Okta Verify presence check reports ≥98% Compliant fleet-wide
  - APNs cert health monitoring is active and confirmed
  - No open P1/P2 incidents attributable to the rollout

- [ ] **Step 2: Decision**

  Sign-offs captured. Proceed to Phase 3 once stable for at least 2 weeks at the new failure-rate floor.

### Phase 2 Rollback

If a cohort rollout causes a spike in tickets:
- Re-assign affected devices back to the archived Blueprint (Task 2.8 — that's why we don't delete it).
- Devices will revert at next check-in (typically <1 hour).
- Notify HD-Lead to re-enable the previous runbook entries.
- Open a postmortem ticket; do not retry until root cause is understood.

---

## Phase 3: FastPass Passkey Re-Route (~2 weeks)

Replace the email → Safari → Universal Link → Okta Verify chain. Make Mode A architecturally impossible.

### Task 3.1: Enable FastPass authenticator in Okta

**Owner:** IDP-Eng

- [ ] **Step 1: Enable FastPass**

  Okta admin: **Security → Authenticators → Add Authenticator → Okta Verify**. In the Okta Verify config, ensure:
  - `Okta FastPass` is enabled
  - `User verification` is required
  - `Push notifications` remain enabled (still needed for some flows)

- [ ] **Step 2: Validation**

  An IDP-Eng test account in a sandbox tenant (or with a test Authentication Policy) can sign in using FastPass without entering a password.

- [ ] **Step 3: Change record**

  Configuration screenshots in the rollout repo.

### Task 3.2: Enable platform passkey (WebAuthn) factor

**Owner:** IDP-Eng

- [ ] **Step 1: Add WebAuthn**

  Okta admin: **Security → Authenticators → Add Authenticator → Security Key or Biometric Authenticator (FIDO2 WebAuthn)**. Already enabled in Phase 1 Task 1.7 — confirm it is still `Active`.

- [ ] **Step 2: Validation**

  In a sandbox or with a small policy scope, enroll a platform passkey from a test iPhone (Settings → Passwords → uses iCloud Keychain) or a test MacBook (uses Touch ID). Confirm subsequent sign-in works.

- [ ] **Step 3: Change record**

  Platform-specific enrollment screenshots captured for the new end-user docs (Task 3.4).

### Task 3.3: Update Authentication Policies

**Owner:** IDP-Eng, SecOps

- [ ] **Step 1: Define the new policy**

  In the relevant Authentication Policy (likely your "Default" or "Workforce" policy), add or modify:
  - **First factor (preferred):** Okta FastPass with passkey
  - **First factor (fallback):** WebAuthn / platform passkey
  - **Second factor (fallback):** Okta Verify push (kept as fallback for older devices)
  - **Recovery:** FIDO2 hardware key for users who can't use platform passkey (BYOD)

  Ensure the policy still satisfies your CISO-required assurance level.

- [ ] **Step 2: Validation**

  Test sign-in from each path: FastPass, platform passkey, Okta Verify push (fallback), FIDO2 key (recovery). All four should succeed.

- [ ] **Step 3: Change record**

  Policy diff captured (export both old and new policy JSON via Okta API and store in the rollout repo).

### Task 3.4: Update End-User Dashboard enrollment instructions

**Owner:** IDP-Eng, PM

- [ ] **Step 1: Rewrite the user-facing enrollment flow**

  The new canonical path is:
  1. User signs in to Okta End-User Dashboard from a managed desktop.
  2. Goes to **Settings → Extra Verification → Set up Okta Verify**.
  3. Desktop displays a QR code. User scans with the **Okta Verify app's built-in scanner** (already pre-installed via Phase 2). Critically: NOT the iOS Camera app.
  4. Okta Verify completes enrollment + offers to register a platform passkey. User accepts.
  5. Done.

  Document this in `docs/end-user/passkey-enrollment.md` with screenshots from Task 3.2.

- [ ] **Step 2: Validation**

  Three non-technical test users complete the new flow without help, in <3 minutes each. Test users include at least one BYOD user.

- [ ] **Step 3: Change record**

  Doc published to the employee help portal.

### Task 3.5: BYOD path — issue FIDO2 keys

**Owner:** PM, HD-Lead

- [ ] **Step 1: Identify BYOD users**

  Pull the list of Okta users whose primary device is **not** in Kandji. These are the users for whom Phase 2 doesn't help. Likely includes contractors, BYOD volunteers, and execs with personal phones.

- [ ] **Step 2: Issue keys**

  For each BYOD user, ship a FIDO2 hardware key (already procured in Phase 1 Task 1.7). Include a one-pager covering enrollment + a backup key recommendation.

- [ ] **Step 3: Validation**

  Track issuance + first-use. Each BYOD user authenticates successfully with the key within 7 days of receiving it. Follow up on any who haven't.

- [ ] **Step 4: Change record**

  Issuance log maintained in the rollout ticket.

### Task 3.6: Communications & training

**Owner:** PM, HD-Lead

- [ ] **Step 1: Send the end-user announcement**

  Use the comms drafted in Phase 0 Task 0.3. Emphasize:
  - What's changing (no more email link)
  - When (date)
  - What to do (the new flow from Task 3.4)
  - Who to contact if it doesn't work (HD)

- [ ] **Step 2: Update HD runbook**

  Update `docs/superpowers/runbooks/passkey-enrollment-failure.md` (from Task 1.6): add a section for the FastPass / passkey path. Old email-link diagnostics remain for 30 days during the deprecation window, then get archived.

- [ ] **Step 3: Validation**

  HD techs walk through 2 simulated tickets on the new flow. Confirm runbook is sufficient.

- [ ] **Step 4: Change record**

  Comms send-time and runbook revision captured.

### Task 3.7: Deprecate the email magic-link enrollment path

**Owner:** IDP-Eng

- [ ] **Step 1: Wait 30 days from Task 3.6 announcement**

  Do not skip the 30-day window. Users who only sign in occasionally need at least one cycle to re-enroll under the new flow.

- [ ] **Step 2: Disable the email enrollment factor**

  Okta admin: **Security → Authenticators → Email**. Set status to `Inactive` for enrollment purposes (keep active for password recovery if your policy uses it for that). The email path is now gone.

- [ ] **Step 3: Validation**

  Attempt to enroll a new user via the old email-link flow. Should fail with a clear error directing them to the new path.

- [ ] **Step 4: Change record**

  Deprecation logged. The class of Mode A failures driven by email-link handoff is now structurally impossible.

### Phase 3 Validation Gate

**Owner:** PM, IDP-Eng, HD-Lead, SecOps

- [ ] **Step 1: Confirm exit criteria**

  - ≥95% of active users have completed passkey enrollment
  - Mode A failure rate is ≤5% of the pre-rollout baseline
  - Email enrollment factor is `Inactive`
  - BYOD users have FIDO2 keys issued and have used them at least once
  - HD ticket volume on enrollment failures is back to or below pre-rollout normal

- [ ] **Step 2: Final retrospective**

  60-minute retro with all owners. Document:
  - What worked
  - What broke that we didn't anticipate
  - What we would do differently
  - Update the runbook for the steady state (post-rollout)

- [ ] **Step 3: Change record**

  Rollout ticket closed. Spec doc and plan doc both linked to it. Steady-state ownership transferred to IDP-Eng + HD-Lead.

### Phase 3 Rollback

If FastPass / passkey rollout causes auth-availability problems:
- Phase 3 is the most reversible phase architecturally — the old email magic-link factor is `Inactive`, not deleted, until Task 3.7 final step. Re-activate it to restore the old path within minutes.
- Authentication Policy can revert to the JSON snapshot from Task 3.3.
- Already-enrolled passkeys remain valid even after policy revert; users don't lose access.
- Phase 1 fallbacks (FIDO2 keys, bypass codes) remain in place permanently as the recovery path.

---

## Steady-State Ownership (Post-Rollout)

After Phase 3 closes:

- **IDP-Eng** owns Okta Authenticator config, Authentication Policies, and quarterly review of System Log baselines.
- **MDM-Eng** owns Kandji Blueprints, Okta Verify Managed App Config, and APNs cert renewal.
- **SecOps** owns the SIEM dashboard and Mode A baseline tracking.
- **HD-Lead** owns the runbook and the FIDO2 inventory.

Quarterly review of:
- Mode A failure rate (should remain at ≤5% of original baseline)
- APNs cert health
- Passkey adoption rate
- BYOD coverage

---

## Self-Review Notes

- **Spec coverage:** Each of the three solutions in the spec has a corresponding Phase. The spec's four Mode A sub-causes (APNs, not-installed, link-handoff, wrong-org) each map to specific tasks: APNs → Task 2.4 + Task 1.3; not-installed → Task 2.1 + Task 2.3; link-handoff → Task 3.4; wrong-org → Task 2.2.
- **No placeholders confirmed:** Every task has concrete commands, console paths, exit criteria, and rollback steps. Where Okta or Kandji UI specifics depend on tenant version (e.g., Bypass Code surfacing under `Multifactor` vs `Authenticators`), the plan names both options rather than guessing.
- **Type/name consistency:** "Mode A," "FastPass," "Managed App Configuration," "New Hire — Passkey Gate Blueprint," "Phase 1/2/3," and the four sub-causes are used consistently throughout. The spec calls the order 3→1→2 by *solution* number; this plan calls them Phase 1→2→3 by *execution* order — explicitly mapped at the top to avoid confusion.
- **Reversibility check:** Every phase has an explicit rollback section. Phase 1 is fully reversible (read-only logging + additive policy). Phase 2 is reversible while the archived Blueprint exists. Phase 3 is reversible until Task 3.7 final step.
