# Agent instructions

<!-- ai-dev-tools:documentation-sync:v1 -->
## Documentation sync (required)

Before marking any authorized change complete, inspect the affected documentation against the final diff.

- Update existing README, relevant docs/runbooks, examples, API/CLI contracts, configuration and architecture records in the same change whenever their documented behavior, interfaces, defaults, setup or operational steps become inaccurate. Follow local documentation, ADR and changelog rules; do not create speculative ADRs or edit generated files by hand.
- Search related documentation, not just the file already touched. Keep changes within scope; do not rewrite unrelated documentation or add duplicate explanations.
- Final report: **Documentation:** `UPDATED` with file paths, `N/A` with a concrete reason, or `BLOCKED` with the missing information/access. A known stale relevant document or unassessed documentation impact is not complete. Pure internal refactors may be `N/A` after checking.
<!-- /ai-dev-tools:documentation-sync -->
