# Changelog

All notable changes to `esquisse-skill` will be documented in this file.

## [2.2.0] - 2026-12-17
### Fixed
- Synced `README.md`, `docs/README.ko.md`, and all 3 `examples/` to match v2.2 labels (`Have / Missing / Placeholder`), domain-split sketches, and single Stage 1 Pass Gates.
- Removed `70 / 20 / 10` ratio from `examples/03-strategy-deck.md` and replaced it with a slide-by-slide map.
- Resolved trigger clash around `"구도"` and added hard-negative regression cases to `tests/trigger-eval.yaml`.
- Upgraded `.github/workflows/lint-skill.yml` with `permissions: contents: read`, real `PyYAML` frontmatter validation, and eval-file checks.
- Clarified `read-only` lookup vs. write rules and explicit `GO` approval phrases in `SKILL.md`.

## [2.1.0] - 2026-12-17
### Added
- Domain-matched rough sketch rules (`1U` + `70/20/10` only for visual/3D/UI/video; 3 to 5 line map for code/docs/decks).
- Execution contract: read-only before `GO`, Stage 1 only after `GO`.

## [2.0.0] - 2026-12-17
### Added
- Initial GitHub-ready bilingual package (`SKILL.md`, `README.md`, `docs/README.ko.md`, MIT `LICENSE`, `CONTRIBUTING.md`, `examples/`).
