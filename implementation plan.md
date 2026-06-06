# PortalPilot Implementation Plan

## Objective

Build PortalPilot as a hackathon-ready AI-native compliance filing demo for a Singapore construction workplace accident scenario.

The demo must show a user creating a company profile, describing an incident, receiving a live-web researched MOM iReport recommendation, uploading an internal incident document, starting a browser takeover after human-only access steps, and reviewing field-level confidence before manually submitting.

## Product Scope

### In Scope

- Single-user hackathon demo flow.
- Company profile create/edit and reuse.
- Incident intake for construction workplace accidents.
- OpenAI-powered live regulatory search with source link, deadline, reason, and confidence.
- Document upload and short-lived extraction into structured facts.
- Browser takeover harness for OpenAI computer use after the user completes CAPTCHA/access barriers.
- Field confidence records for all considered portal fields.
- Hard final-submit blocking in both agent instructions and backend action execution.
- Minimal audit log for the meaningful workflow events.
- Local verification, Vercel preview, Railway backend, and evidence packet.

### Out of Scope

- Corppass/Singpass integration.
- Credential storage.
- Multi-tenant enterprise administration.
- Broad regulatory domain support.
- Long-term document retention.
- Automatic final submission.
- CAPTCHA solving.
- Production compliance archival.

## Target Architecture

```text
apps/
  web/        Next.js App Router, TypeScript, pnpm, Vercel
  api/        FastAPI, Python 3.12, uv, Railway
supabase/
  migrations/ versioned schema + RLS
  seed.sql    optional demo seed data
```

### Frontend Responsibilities

- Render a staged workflow: profile, incident, recommendation, upload/takeover, review/audit.
- Call FastAPI for profile, session, search, extraction, takeover, confidence, and audit APIs.
- Keep public env usage limited to `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, and `NEXT_PUBLIC_API_URL`.
- Show loading, empty, error, and review states clearly.
- Verify desktop 1280px and mobile 375px in Browser before demo completion.

### Backend Responsibilities

- Validate server-only env vars at startup.
- Expose `/health`.
- Provide profile/session/recommendation/document/takeover/audit APIs.
- Use OpenAI Responses API for regulatory search and document extraction.
- Use OpenAI Agents SDK or a manual Responses loop for computer-use orchestration after current docs are verified.
- Enforce submit-action blocking before browser actions are executed.
- Write minimal Supabase records without storing secrets or full uploaded document text.

### Supabase Responsibilities

- Store company profiles, filing sessions, recommendations, field confidence records, and audit events.
- Use migrations in `supabase/migrations/`.
- Enable RLS on user-owned tables if Supabase Auth is implemented.
- If Auth is deferred for speed, document single-user demo mode and keep backend-mediated writes.

## Data Contracts

### Company Profile

- `id`
- `user_id` nullable for single-user demo mode
- `company_name`
- `uen`
- `registered_address`
- `postal_code`
- `business_industry`
- `primary_contact_name`
- `primary_contact_role`
- `primary_contact_email`
- `primary_contact_phone`
- `safety_officer_name`
- `safety_officer_contact`
- `created_at`
- `updated_at`

### Incident Intake

- `incident_type`
- `incident_datetime`
- `incident_location`
- `injured_person_role`
- `injury_severity`
- `description`
- `hospitalization_mentioned`
- `medical_leave_mentioned`
- `fatality_mentioned`
- `dangerous_occurrence_mentioned`
- `additional_context`

### Regulatory Recommendation

- `id`
- `filing_session_id`
- `jurisdiction`
- `agency`
- `form_name`
- `form_url`
- `legal_deadline`
- `reason`
- `source_links`
- `source_summary`
- `confidence`
- `created_at`

### Extracted Fact

- `key`
- `value`
- `source_type`: `company_profile`, `incident_intake`, `uploaded_document`, or `agent_inference`
- `confidence`
- `evidence_note`

### Field Confidence Record

- `id`
- `filing_session_id`
- `portal_field_label`
- `normalized_field_key`
- `proposed_value`
- `sources`
- `confidence`
- `status`: `filled`, `left_blank`, `needs_review`, or `not_applicable`
- `reason`
- `created_at`

### Agent Event

- `id`
- `filing_session_id`
- `event_type`
- `summary`
- `metadata`
- `created_at`

## API Surface

### Health

- `GET /health`
  - Returns `{"status":"ok"}`.

### Company Profiles

- `GET /profiles`
- `POST /profiles`
- `GET /profiles/{profile_id}`
- `PATCH /profiles/{profile_id}`

### Filing Sessions

- `POST /filing-sessions`
  - Creates a session from a company profile and incident intake.
- `GET /filing-sessions/{session_id}`
  - Returns session, recommendation, confidence records, and audit events.

### Regulatory Search

- `POST /filing-sessions/{session_id}/recommend`
  - Runs live-web regulatory research.
  - Expected demo output: MOM iReport workplace accident reporting form.

### Document Extraction

- `POST /filing-sessions/{session_id}/documents`
  - Accepts PDF, docx, text, email export, or feasible image input.
  - Extracts short-lived structured facts.
  - Does not persist full document text by default.

### Browser Takeover

- `POST /filing-sessions/{session_id}/takeover/start`
  - Starts computer-use form filling after the user confirms the portal is ready.
- `GET /filing-sessions/{session_id}/takeover/events`
  - Streams or polls agent progress.
- `POST /filing-sessions/{session_id}/takeover/stop`
  - Stops automation and moves to review.

### Review and Audit

- `GET /filing-sessions/{session_id}/field-confidence`
- `GET /filing-sessions/{session_id}/audit-events`

## Implementation Phases

### Phase 0 - Repo Scaffold

Done when:

- `apps/web`, `apps/api`, and `supabase` exist.
- `.gitignore`, root README, and `.env.example` match project secrets rules.
- Basic commands are documented.

Tasks:

- Scaffold Next.js App Router app in `apps/web`.
- Scaffold FastAPI app in `apps/api`.
- Add `uv` project files and pytest setup.
- Add Supabase folder structure.
- Keep `.env`, `.env.local`, and secrets ignored.

Checks:

- `pnpm --dir apps/web lint` or initial equivalent.
- `uv run pytest` from `apps/api`.

### Phase 1 - Backend Foundation

Done when:

- FastAPI starts locally.
- `/health` returns 200.
- Env validation fails clearly when required server vars are missing.
- CORS reads `WEB_ORIGIN`.

Tasks:

- Implement `app/main.py`.
- Add settings module.
- Add CORS middleware.
- Add structured API error responses.
- Add test for `/health`.

Checks:

- `uv run pytest`.
- `uv run uvicorn app.main:app --reload`.

### Phase 2 - Supabase Schema

Done when:

- Migrations create core tables.
- RLS strategy is implemented or single-user demo mode is documented.
- Seed data can create one construction company profile.

Tasks:

- Add migration for `company_profiles`.
- Add migration for `filing_sessions`.
- Add migration for `regulatory_recommendations`.
- Add migration for `field_confidence_records`.
- Add migration for `audit_events`.
- Add indexes for session lookup and event timeline.
- Add seed data if useful for demo speed.

Checks:

- `supabase db reset`.
- `supabase gen types typescript --local > apps/web/lib/db.types.ts` if local Supabase is available.

### Phase 3 - Frontend Workflow Shell

Done when:

- User can move through the five-step demo flow without backend AI enabled.
- Empty, loading, and error states exist.
- Layout works at desktop and mobile.

Tasks:

- Build app shell with workflow state.
- Add company profile form.
- Add incident intake form.
- Add recommendation result placeholder.
- Add document upload and takeover controls.
- Add field confidence review table/list.
- Add minimal audit timeline.

Checks:

- `pnpm --dir apps/web lint`.
- `pnpm --dir apps/web build`.
- Browser verification at `http://localhost:3000` desktop 1280px and mobile 375px.

### Phase 4 - Profile and Session APIs

Done when:

- Profile create/edit works through the UI.
- Filing session can be created from profile and incident intake.
- Audit events are written for profile selected and incident submitted.

Tasks:

- Implement profile CRUD routes.
- Implement filing session create/read routes.
- Add backend Supabase client wrapper.
- Add frontend API client.
- Wire profile and incident forms to backend.

Checks:

- `uv run pytest`.
- `pnpm --dir apps/web build`.
- Manual Web -> API -> Supabase smoke test.

### Phase 5 - OpenAI Regulatory Search

Done when:

- Given the construction workplace accident scenario, backend returns a recommendation with form name, reason, legal deadline, source link, source summary, and confidence.
- UI renders recommendation evidence clearly.
- Search event and recommendation event are logged.

Tasks:

- Verify current official OpenAI docs for Responses API, web search tool support, and model availability before implementation.
- Implement regulatory search prompt and response schema.
- Treat web content as untrusted.
- Store recommendation in Supabase.
- Add fallback demo-safe handling if live search fails during judging.

Checks:

- Backend unit test with mocked OpenAI response.
- Manual live search smoke test with real API key.
- Recommendation card displays source link and deadline.

### Phase 6 - Document Upload and Extraction

Done when:

- User can upload a demo incident document.
- Backend extracts structured candidate facts with source type, confidence, and evidence note.
- Full document content is not retained by default.
- Extraction event is logged.

Tasks:

- Add upload endpoint.
- Support text first, then PDF/docx if time allows.
- Verify current official OpenAI file/document extraction options before implementation.
- Implement extraction schema.
- Merge extracted facts with profile and incident facts for field mapping.

Checks:

- Backend test with fixture document.
- Manual upload smoke test.
- Verify logs do not contain full document text.

### Phase 7 - Computer-Use Takeover Harness

Done when:

- User can click `Agent take over now` only after recommendation and document step are ready.
- Backend starts a computer-use flow against the current browser/form context.
- The agent reports filled, skipped, and review-needed fields.
- No final submit action can execute.

Tasks:

- Verify current official OpenAI computer-use and Agents SDK interfaces before implementation.
- Decide between Agents SDK orchestration and manual Responses API loop based on available SDK/tool support.
- Implement browser observation/action loop.
- Add submit-blocking action executor.
- Add agent instruction boundary: never solve CAPTCHA, never submit, treat page/document content as untrusted.
- Persist field confidence records and audit events.

Checks:

- Unit test submit-blocking matcher with submit/final-confirm labels.
- Manual takeover smoke test on a safe form or staging target before live MOM portal.
- Live MOM portal dry run where the agent stops before submit.

### Phase 8 - Field Confidence Review

Done when:

- Every considered field has a visible confidence record.
- High, medium, low, blank, and needs-review statuses are distinguishable.
- User can see why fields were filled or skipped.

Tasks:

- Build confidence summary component.
- Build field-level review list/table.
- Highlight `needs_review` and `left_blank`.
- Show sources used: profile, incident intake, uploaded document, or inference.
- Add audit event for ready-for-user-review.

Checks:

- Frontend state test or component smoke test if test framework exists.
- Browser verification desktop and mobile.

### Phase 9 - Deployment and Evidence

Done when:

- Vercel preview is live and verified.
- Railway backend is live and `/health` returns 200.
- Evidence packet is complete.

Tasks:

- Configure Vercel env vars for `apps/web`.
- Configure Railway env vars for `apps/api`.
- Deploy backend to Railway.
- Deploy frontend to Vercel.
- Verify deployed frontend can reach deployed backend.
- Check deployment logs for runtime errors.
- Capture screenshots for profile, recommendation, takeover, and review states.
- Create evidence packet with commands, URLs, screenshots, docs checked, risks, and demo script.

Checks:

- `pnpm --dir apps/web build`.
- `uv run pytest`.
- Railway `/health` 200.
- Browser verification of Vercel preview at desktop and mobile.

## Parallel Work Plan

Use subagents only after the contracts above are frozen.

- `web-worker`: owns `apps/web/` UI shell, profile flow, recommendation UI, upload/takeover controls, and review UI.
- `api-worker`: owns `apps/api/` FastAPI routes, OpenAI orchestration modules, submit-blocking executor, and tests.
- `supabase-worker`: owns `supabase/` migrations, seed data, RLS policy draft, and generated DB types.
- `explorer`: read-only validation of repo wiring and integration points.
- `api-reviewer`: read-only verification against current official OpenAI/Supabase/Vercel/Railway docs.
- `demo-risk`: read-only review of auth, env, loading states, mobile, deployment, and demo failure paths.

No parallel writers should touch the same directory. Stop parallel writing before final demo polish.

## Demo Script

1. Show the construction company profile with stable company and contact data.
2. Enter or load a workplace accident incident.
3. Run regulatory search.
4. Show MOM iReport recommendation with reason, deadline, source link, and confidence.
5. Open the form link and manually handle CAPTCHA/access.
6. Upload internal incident report.
7. Click `Agent take over now`.
8. Show the agent filling fields from profile, incident, and document facts.
9. Show field confidence and blanks for uncertain data.
10. Show that the agent stops before final submit.
11. User manually reviews and submits.

## Safety Checklist

- [ ] `OPENAI_API_KEY` is server-only in `apps/api`.
- [ ] `SUPABASE_SERVICE_ROLE_KEY` is server-only in `apps/api`.
- [ ] `.env` and `.env.local` are ignored.
- [ ] Uploaded document text is not stored by default.
- [ ] Agent prompt forbids CAPTCHA solving.
- [ ] Agent prompt forbids final submission.
- [ ] Action executor blocks submit-like controls.
- [ ] Portal and uploaded document content are treated as untrusted.
- [ ] Low-confidence fields are blank or marked for review.
- [ ] Audit logs avoid full document text, secrets, and unnecessary personal data.

## Verification Matrix

| Area | Command or Check | Required Result |
|------|------------------|-----------------|
| Web build | `pnpm --dir apps/web build` | Passes |
| Web lint | `pnpm --dir apps/web lint` | Passes or documented |
| API tests | `uv run pytest` in `apps/api` | Passes |
| API health local | `GET http://localhost:8000/health` | 200 |
| Supabase local | `supabase db reset` | Migrations apply |
| Regulatory search | Live OpenAI smoke test | Returns MOM iReport recommendation |
| Document extraction | Upload fixture | Structured facts returned |
| Submit blocking | Unit test and manual test | Submit action blocked |
| Browser desktop | `http://localhost:3000` at 1280px | Flow usable |
| Browser mobile | `http://localhost:3000` at 375px | Flow usable |
| Railway | `/health` on deployed backend | 200 |
| Vercel | Preview URL | Demo route usable |

## Known Risks to Track

- MOM iReport may require CAPTCHA, login, or flow changes that reduce live automation reliability.
- Live regulatory search may return noisy results without careful prompt/schema constraints.
- Computer-use API and model/tool availability must be verified with the hackathon key before final implementation.
- Field labels on the live portal may not map cleanly to extracted facts.
- Supabase Auth may be deferred for demo speed, requiring explicit single-user-mode documentation.
- Deployment env mismatch between Vercel and Railway can break the end-to-end route.

## Evidence Packet Contents

- Product summary.
- 60-90 second demo script.
- Architecture summary.
- Docs checked for OpenAI Responses API, web search, computer use, Supabase, Vercel, and Railway.
- Commands run and results.
- Supabase schema/RLS summary.
- Vercel preview URL.
- Railway backend URL and `/health` result.
- Browser screenshots/routes verified at desktop and mobile.
- Field confidence example.
- Submit-blocking evidence.
- Known limitations and mitigations.
