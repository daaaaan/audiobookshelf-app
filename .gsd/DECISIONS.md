# Decisions Register

<!-- Append-only. Never edit or remove existing rows.
     To reverse a decision, add a new row that supersedes it.
     Read this file at the start of any planning or research phase. -->

| # | When | Scope | Decision | Choice | Rationale | Revisable? | Made By |
|---|------|-------|----------|--------|-----------|------------|---------|
| D001 | M001 | arch | Where tap zone logic lives | Reader.vue handleGesture() — modify existing short-tap path to be zone-aware | Reader.vue already handles all touch events and dispatches prev/next to child components. Zone detection belongs in the existing gesture handler, not in child components. | No | agent |
