# AGENTS.md — Project Documentation

## Project context
Central academic and cross-project knowledge base for IS3200 Digital Business Management (goD-P), Shutter 2000 Plus. The shared Google Docs remain the collaborative report-writing source unless the team explicitly changes that decision.

## Working agreement
- Read README.md, the relevant requirements/decisions and existing code before editing. Treat proposed features and unverified assumptions as such.
- Keep changes focused on the assigned issue. Do not silently change scope, architecture, interfaces, or dependencies; record consequential decisions as ADRs and seek team review.
- Use descriptive branches (feat/, fix/, docs/, test/, chore/), small commits and reviewed pull requests. Do not push directly to protected branches, deploy, publish, or change repository settings without authorization.
- Match established conventions. Prefer simple, maintainable implementations over speculative abstractions; do not introduce microservices or infrastructure without a demonstrated need.
- Add or update relevant tests and documentation. Run the checks available in the repository; report commands, actual outcomes and anything not run. Never claim unverified success.
- Never commit credentials, production environment files, real customer/supplier data, unapproved company assets, raw interview transcripts or confidential business records. Use synthetic fixtures and .env.example with placeholders.
- Keep the public portfolio and company handover distinct; publication, licensing and production access require approval. Do not infer that a project is open source.
- Do not implement cross-repository integrations without a documented agreement; each deliverable must remain independently adoptable.

## Academic scope and evidence
- Follow the faculty goD-P stages: Phase 1 business analysis; Phase 2 deprivation analysis (Week 6); Phase 3 strategic direction; Phase 4 eBusiness model design (Week 10); Phase 5 implementation/integration planning; Phase 6 technology implementation plan (Week 14); oral presentation (Week 15). Do not treat the academic project as merely a software specification.
- Maintain the three pillars: Operational Excellence (company-approved IMS), Customer Relationship Excellence (actionable CRM plan and practical pilot materials), and Digital Market Presence (separate website prototype with optional adoption). Distinguish company-approved, proposed, implemented, tested and adopted states.
- Separate interview-confirmed facts, management claims, public observations, analytical interpretations and hypotheses. Trace claims to dated evidence; mark unknowns and avoid inventing revenue, review causes, user counts, test results, approvals or citations.
- Analysis Report establishes existing business, value realization, supply chain, information representation, environment, competencies and customer deprivation. Strategic Report justifies priorities, future model, stakeholder integration, objectives and measures. Business Plan contains implementation detail. Preserve this separation.

## Documentation conventions
- Google Docs are the current collaborative report sources; store Markdown outlines, approved diagrams and sanitized evidence here. Do not create competing report drafts or overwrite shared documents without explicit direction. Cross-link application repositories once verified; keep API contracts, migrations, technical ADRs and code-specific setup beside code in those repositories.
- Use descriptive Markdown headings, relative links, Mermaid or PlantUML source and readable exported diagrams. Label AS-IS/TO-BE clearly. Number figures/tables in submitted reports and cite sources consistently using the faculty-required style. Use Cambria when producing report documents, not as a Markdown rendering requirement.
- Each evidence entry should record claim, source/date, status, limitation and owner. Keep raw meeting transcripts, identifiable data and financial records in restricted storage outside Git unless authorized. Do not embed report-sharing links or client material in a public repository without approval.
- Record group contribution ownership and decisions transparently. Do not manufacture contribution counts or attribute work to a member without evidence.

## Validation
- Verify Markdown links, heading hierarchy, diagram syntax, source traceability and consistency across reports. Check figures/tables and KPI baselines vs targets. Add a Markdown/diagram CI workflow only after selecting the tools and documenting their commands. Review academic statements against evidence before marking them complete.

## Definition of done
Acceptance criteria addressed, appropriate checks performed or explicitly marked not run, relevant documentation updated, and limitations disclosed. A human reviewer decides whether the change is ready to merge.
