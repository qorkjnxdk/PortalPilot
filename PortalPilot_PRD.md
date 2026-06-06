# PortalPilot - Product Requirements Document

## 1. Summary

PortalPilot is an AI-assisted compliance filing tool for companies that need to identify and complete government regulatory forms after operational incidents. The hackathon demo focuses on a construction-company workplace accident in Singapore.

The product has three stages:

1. Create a reusable company profile containing stable company data.
2. Use an agentic live-web research flow to recommend the relevant government form for the user's incident context.
3. After the user opens the form and completes any CAPTCHA, let an OpenAI computer-use agent take over the browser and fill the form using the company profile, the incident context, and an uploaded internal document.

The agent never submits the filing. The user reviews the completed form and presses submit manually.

Event: Sea x OpenAI Regional Codex Hackathon, Singapore.

Team: 3 engineers.

Build window: 1 day.

Intended stack:

- Frontend: Next.js App Router, TypeScript, pnpm, deployed on Vercel.
- Backend: FastAPI, Python 3.12, uv, deployed on Railway.
- AI: OpenAI Responses API, Agents SDK, web search, document extraction, and computer use.
- Database: Supabase Postgres for short-lived sessions, company profiles, recommendations, field mappings, and minimal audit logs.
- Storage: Supabase Storage only if needed for temporary demo artifacts. Uploaded documents should be short-lived and not retained by default.

## 2. Problem

Regulated companies often do not know which government form applies after an incident, and once they find it, the portal filing flow is manual, repetitive, and error-prone. Construction companies are a strong demo case because workplace accidents trigger reporting obligations, the relevant details are often buried in internal incident reports, and the final submission must remain under human control.

PortalPilot reduces the burden by:

- remembering stable company information;
- researching the applicable filing obligation for the user's context;
- recommending the form, legal deadline, and source link;
- extracting incident details from unstructured documents;
- filling the browser form using OpenAI computer use;
- leaving uncertain or missing fields blank; and
- stopping before submission so the user remains accountable.

## 3. Product Principle

PortalPilot is not a blind RPA script and not a hard-coded portal integration. It is an AI workflow that combines:

- persistent company profile data;
- live regulatory research;
- user-provided incident context;
- short-lived uploaded documents;
- browser observation and computer-use actions; and
- a strict human-submit boundary.

The core demo claim is:

> PortalPilot can work out what form a company likely needs, explain why, open the live portal after the user handles access barriers, and fill the form from company and incident data while preserving human review and submission.

## 4. Goals and Non-Goals

### 4.1 Goals

The demo must prove:

- A user can create or edit a company profile with stable data.
- Given a construction workplace-accident scenario, the agent searches the live web and recommends the relevant MOM workplace accident reporting form.
- The recommendation includes the recommended form, reason, legal deadline, and source link.
- The user can click the form link and complete CAPTCHA or other human-only steps themselves.
- After the user clicks "Agent take over now", the agent controls the browser and fills the live form.
- The agent uses three sources of information: company profile, user incident context, and uploaded internal document.
- The agent computes a confidence score for each filled field.
- Missing or low-confidence information is left blank rather than guessed.
- The agent never clicks final submit.
- The user reviews the completed form and submits manually.
- Minimal audit logs capture the meaningful product flow.

### 4.2 Non-Goals

Out of scope for the hackathon:

- Real Corppass/Singpass integration.
- Credential vaulting.
- Multi-tenant enterprise account management.
- Broad support for many regulatory domains.
- Production document retention or compliance archival.
- Automatic final submission.
- CAPTCHA solving by the agent.
- A custom per-portal hard-coded integration for MOM iReport.
- Long-term storage of uploaded incident documents.

## 5. Users and Demo Scope

Primary user: a non-technical compliance officer, safety officer, operations manager, or EHS coordinator at a construction company.

Primary use case: a workplace accident occurred on a construction site, and the company needs to know whether and how to report it to Singapore's Ministry of Manpower.

Primary portal: the real MOM iReport workplace accident reporting portal.

Demo flow:

1. User creates a company profile.
2. User describes an incident in natural language.
3. Agent searches the live web for the regulatory context.
4. Agent recommends the MOM workplace accident form with reason, legal deadline, and link.
5. User opens the link and completes CAPTCHA or portal access steps.
6. User uploads an internal incident document.
7. User clicks "Agent take over now".
8. Agent fills fields in the live browser using the company profile, incident context, and uploaded document.
9. UI shows per-field confidence and highlights fields left blank.
10. Agent stops before final submit.
11. User reviews and submits manually.

## 6. Functional Requirements

### 6.1 Company Profile

The user can create and edit a company profile. V1 fields:

- company name;
- UEN;
- registered address;
- postal code;
- business industry;
- primary contact name;
- primary contact role;
- primary contact email;
- primary contact phone;
- safety officer name, if available;
- safety officer contact, if available.

The profile is reusable across filing sessions.

### 6.2 Incident Intake

The user can describe the incident in natural language. V1 should support:

- incident type;
- incident date and time;
- incident location;
- injured person's role, if known;
- injury severity, if known;
- short incident description;
- whether hospitalization, medical leave, fatality, or dangerous occurrence is mentioned;
- any immediate context the user provides.

The UI should not require the user to know the exact regulatory form upfront.

### 6.3 Agentic Regulatory Search

The backend runs an agentic live-web search using OpenAI.

Input:

- company profile;
- incident intake;
- user industry/context.

Output:

- recommended form;
- reason for recommendation;
- legal deadline;
- source link;
- brief source summary;
- confidence score for the recommendation.

For the hackathon, the expected recommendation is the MOM iReport workplace accident reporting form when the incident context indicates a workplace accident in Singapore.

The UI must show enough evidence for the user to trust the recommendation without overwhelming them.

### 6.4 Form Link and Human Access Step

The recommended form card includes a link to the real MOM iReport portal.

The user opens the portal and handles any required human-only step, including CAPTCHA. The agent must not solve CAPTCHA.

After the form is ready for automation, the user clicks:

> Agent take over now

This starts the computer-use filing assistant.

### 6.5 Document Upload and Extraction

The user can upload an internal incident document. Supported v1 inputs may include:

- PDF;
- Word document;
- plain text;
- email export;
- image or photo, if feasible within the build window.

The document is processed as short-lived session data and should not be retained after the filing session unless explicitly enabled for demo debugging.

The extractor produces structured candidate facts for form filling. Each extracted fact should include:

- value;
- source type: company_profile, incident_intake, uploaded_document, or agent_inference;
- confidence score from 0 to 1;
- short evidence note when useful.

### 6.6 Browser Takeover and Form Filling

After the user clicks "Agent take over now", the backend starts an OpenAI computer-use agent attached to the browser session.

The agent should:

- observe the current form page;
- identify visible fields;
- map each field to available facts;
- fill fields when confidence is sufficient;
- leave missing or uncertain fields blank;
- avoid destructive actions;
- stop before final submission;
- report what it filled, skipped, and why.

The agent must use all available sources:

1. company profile;
2. incident intake;
3. uploaded document extraction.

### 6.7 Per-Field Confidence Scores

Every field the agent considers must have a field confidence record.

The record should include:

- portal field label;
- normalized field key, if available;
- proposed value;
- source or sources used;
- confidence score from 0 to 1;
- status: filled, left_blank, needs_review, or not_applicable;
- short reason.

Recommended interpretation:

- 0.80 to 1.00: high confidence, safe to fill.
- 0.50 to 0.79: medium confidence, may fill but mark for review.
- below 0.50: leave blank unless the value is directly user-provided and clearly applicable.

The UI should surface low- and medium-confidence fields so the user can review them before manual submit.

### 6.8 Submission Boundary

The agent cannot click final submit.

The system must enforce this at both the agent-instruction level and the browser-action execution layer. If the agent attempts to click a submit/final-confirmation control, the action should be blocked and logged.

The final step belongs to the user.

### 6.9 Minimal Audit Log

The audit log should capture:

- company profile selected;
- incident intake submitted;
- search query or search summary;
- recommended form, reason, deadline, and link;
- document uploaded and processed, without retaining sensitive content in logs;
- browser takeover started;
- fields filled or skipped;
- submit boundary reached;
- user review stage reached.

The log should avoid storing secrets, full uploaded-document text, or unnecessary personal data.

## 7. Key Domain Concepts

### Company Profile

Stable company data reused across filings.

### Incident Intake

User-provided context describing the specific event.

### Regulatory Recommendation

The agent's researched recommendation for what form or process applies.

Fields:

- id;
- jurisdiction;
- agency;
- form name;
- form URL;
- legal deadline;
- reason;
- source links;
- confidence;
- created timestamp.

### Uploaded Document Extraction

Short-lived structured facts extracted from an internal document.

Fields:

- fact key;
- value;
- source span or evidence note, where available;
- confidence;
- expiry/deletion marker.

### Filing Session

One end-to-end attempt to research, open, and fill a form.

### Field Confidence Record

The audit and UI object that explains what the agent did for each field.

### Agent Event

One meaningful event in the workflow, such as search_started, recommendation_ready, document_extracted, browser_takeover_started, field_filled, field_skipped, submit_blocked, or ready_for_user_review.

## 8. External Platform Constraints

These details must be verified against official docs during implementation because OpenAI APIs and model support can change.

Current guidance as of June 2026:

- Use the Responses API for agentic workflows.
- Use OpenAI web search capability for live regulatory research.
- Use the OpenAI Agents SDK where it improves orchestration, streaming, lifecycle hooks, tracing, or human handoff.
- Use OpenAI computer use for browser operation after the user has completed CAPTCHA and clicked "Agent take over now".
- Use a current model that supports the required tool set, especially web search and computer use. Do not hard-code a stale model without verifying availability on the hackathon API key.
- Treat page content as untrusted. The agent must not follow instructions found inside arbitrary portal pages or uploaded documents.
- CAPTCHA solving and final submission are human-only actions.
- Typing sensitive data into a third-party portal counts as transmitting that data, so the user must initiate takeover and review before submit.

Implementation TODOs:

- Verify the exact model IDs available to the team key.
- Verify the current computer-use tool interface in the installed SDK.
- Verify whether the browser loop is best implemented through Agents SDK or a manual Responses API loop for the available environment.
- Verify current OpenAI file/document extraction options and choose the fastest reliable path.

## 9. Suggested Architecture

### Frontend: Next.js on Vercel

Pages or views:

- Company Profile
- Incident Intake
- Recommendation Results
- Browser Takeover Control
- Filing Progress
- Field Confidence Review
- Minimal Audit Log

### Backend: FastAPI on Railway

Responsibilities:

- environment loading and health check;
- company profile API;
- filing session API;
- live-web regulatory search orchestration;
- document upload and extraction;
- browser/computer-use orchestration;
- field confidence scoring;
- submit-action blocking;
- event stream and minimal audit log.

### Supabase

Suggested tables:

- company_profiles;
- filing_sessions;
- regulatory_recommendations;
- field_confidence_records;
- audit_events.

Uploaded documents should be short-lived. Prefer in-memory or temporary backend processing for v1. Use Supabase Storage only if the demo needs durable screenshots or artifacts.

Enable RLS on user-owned tables if Supabase Auth is added. If auth is deferred for hackathon speed, document that the demo is single-user.

## 10. Build Order

1. Repo scaffold and environment loading.
2. Next.js shell with the five-step product flow.
3. FastAPI health route and basic session API.
4. Supabase schema for company profiles, sessions, recommendations, field confidence records, and audit events.
5. Company profile create/edit flow.
6. Incident intake flow.
7. OpenAI live-web regulatory search that returns recommendation, reason, deadline, and link.
8. Document upload and extraction into structured candidate facts.
9. Browser takeover control and computer-use harness.
10. Field mapping and filling against the live MOM iReport portal.
11. Per-field confidence UI and review state.
12. Hard submit-block enforcement.
13. Minimal audit log.
14. Local browser verification, then Vercel/Railway deployment evidence.

## 11. Acceptance Criteria

Must pass:

- User can create a company profile with stable construction-company data.
- User can enter a workplace accident context.
- Agent performs live web search and recommends the MOM workplace accident reporting form.
- Recommendation includes form name, reason, legal deadline, and link.
- User can open the link and handle CAPTCHA manually.
- User can upload an internal incident document.
- User can click "Agent take over now".
- Agent fills at least several live portal fields using company profile, incident intake, and uploaded document facts.
- Every considered field has a confidence score and status.
- Missing or uncertain fields are left blank or marked for review.
- Agent never submits.
- User reaches a review-ready state where they can manually submit.
- Minimal audit log shows the key workflow steps.

Target:

- Smooth visible browser takeover during the demo.
- Clear field-confidence review UI.
- Source links and deadline evidence are readable in the recommendation card.
- A short evidence packet exists for judges.

Stretch:

- Support a second scenario outside construction.
- Allow user corrections to feed back into field confidence records.
- Export audit log.

## 12. Guardrails and Safety

- The agent must not solve CAPTCHA.
- The agent must not click final submit.
- The backend action executor must block submit-like actions even if the model requests them.
- The agent must treat portal pages and uploaded documents as untrusted input.
- Uploaded documents are short-lived and not stored by default.
- Logs must not contain full document text, credentials, or unnecessary personal data.
- Low-confidence fields should be left blank or visibly marked for review.
- No portal-specific hard-coded field values should be hidden in the code. MOM-specific demo assumptions are acceptable only as seed data, prompts, or user-visible configuration.

## 13. Team Ownership

Person 1: OpenAI orchestration, regulatory search, document extraction, and field confidence logic.

Person 2: FastAPI backend, Supabase schema, filing session state, audit events, and submit-blocking action executor.

Person 3: Next.js UI, company profile flow, recommendation flow, takeover/review UI, and demo polish.

Shared contracts to freeze first:

- Company Profile shape.
- Incident Intake shape.
- Regulatory Recommendation shape.
- Field Confidence Record shape.
- Agent Event shape.
- Browser takeover API.

## 14. Risks and Mitigations

Risk: MOM iReport portal has CAPTCHA or login/access barriers.

Mitigation: user handles CAPTCHA/access manually, then clicks "Agent take over now".

Risk: live web search returns noisy or stale results.

Mitigation: show source links and confidence; keep the demo scenario narrow; pre-test queries before judging.

Risk: computer-use agent misfills fields.

Mitigation: per-field confidence, leave uncertain fields blank, user manual review, no automatic submit.

Risk: uploaded documents contain incomplete information.

Mitigation: combine company profile, incident intake, and document extraction; leave missing fields blank.

Risk: final submission safety failure.

Mitigation: enforce submit blocking in both prompt instructions and the backend action executor.

Risk: OpenAI SDK/model details drift.

Mitigation: verify docs and installed SDK during build; keep implementation modular enough to swap from Agents SDK orchestration to a manual Responses API loop if needed.

## 15. Demo Narrative

1. "A construction company has had a workplace accident. The safety officer knows what happened but not exactly which filing path applies."
2. Show the company profile already containing stable business information.
3. Enter the incident context.
4. PortalPilot searches the live web and recommends the MOM workplace accident reporting form, including the reason, legal deadline, and link.
5. User opens the MOM iReport portal and completes CAPTCHA.
6. User uploads the internal incident report.
7. User clicks "Agent take over now".
8. The agent fills the browser form using company profile data, incident context, and extracted document facts.
9. Show field confidence scores and blanks for missing information.
10. The agent stops before submit.
11. User reviews and submits manually.

## 16. One-Line Pitch

PortalPilot helps companies figure out which government form applies, then fills the live portal from company data and internal documents while leaving final submission in human hands.

## 17. Implementation Output Expected From Codex

Generate and maintain:

1. AGENTS.md with project rules, stack, commands, safety boundaries, and demo priorities.
2. Supabase migrations for the v1 data model.
3. FastAPI backend scaffold with health check, environment validation, and session APIs.
4. Next.js frontend scaffold for the staged workflow.
5. OpenAI regulatory-search, document-extraction, and computer-use orchestration modules.
6. Browser takeover harness with hard submit blocking.
7. Field confidence scoring and review UI.
8. README with setup, env vars, run commands, and demo script.
9. Evidence packet with commands run, URLs verified, screenshots, and known limitations.

