# Probe — codebase-health-pass

- Date: 2026-10-17
- Question: Across the whole app (apps/frontend, apps/backend, scripts), where are
  patterns misaligned, where is work inefficient, and where are shared things
  re-created per tool page instead of reused — loaded data & API clients, shared
  UI pieces (components/hooks), and colour personalities (palettes, favicons,
  ambient scenes)? Which findings F-01–F-11 from the 2026-08-23
  codebase-duplication-audit still stand? Output: ranked findings, grouped into
  cleanup clusters for `/graph-kickoff`, with small behavior-preserving fixes
  routed to `codehealth`.
- Mode: answer, then brief per build-shaped cluster (owner asked for the cleanup)
- What ran: 3 parallel read-only subagents (data & clients + efficiency; shared UI
  + colour personalities + frontend patterns; backend + scripts + August-audit
  re-check)
- Evidence: FINDINGS-data-and-clients.md, FINDINGS-ui-and-personalities.md,
  FINDINGS-backend-scripts-and-august-audit.md (subagents could not write; the
  driver saved each report verbatim). Rollup: HEALTH-REPORT.md.
- Driver spot-checks: D-01, U-01, U-05, U-07, B-01 confirmed in code. U-02 not
  verified live.
- Briefs: GRAPH-BRIEF-scanner.md, GRAPH-BRIEF-popups.md, GRAPH-BRIEF-card-search.md,
  GRAPH-BRIEF-card-rings.md, GRAPH-BRIEF-backend-health.md. Codehealth queue in
  HEALTH-REPORT.md.
