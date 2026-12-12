# Changelog

Published release notes live on [GitHub Releases](https://github.com/nsgo-dev/nsgo-scenra/releases); upcoming changes wait in [`changelog.d/`](changelog.d/README.md).

## [0.6.3-preview.1] - 2026-12-12

### Fixed

- Accept Windows-style paths in the assistant’s design layout and image tools. (#103 by @vicnoah)
- Explain when a folder is dropped on the assistant on Windows. (#103 by @vicnoah)
- Load Scenra’s design skills with Claude Code and CodeBuddy’s Windows command launchers. (#103 by @vicnoah)
- Keep slow 3D renders available for the assistant to retrieve on Windows. (#103 by @vicnoah)
- Retry replacing a design file when a reader briefly locks it on Windows. (#103 by @vicnoah)

## [0.6.2] - 2026-12-12

### Added

- Show per-turn token counts and live generation speed in the assistant transcript. (#102 by @oneo-me)
- Toggle all models of a provider at once in Settings and dim providers whose models are all off. (#102 by @oneo-me)
- Sync Claude Code's EveryAPI gateway models with EveryAPI provider settings and reuse the `everyapi` CLI sign-in. (#102 by @oneo-me)

### Changed

- Unify coding agents, the built-in agent, Pi's `models.json`, and OpenAI-compatible model services under Agio's Providers settings layout and show usage limits only for enabled providers. (#100 by @oneo-me)
- Keep provider settings scrolled in place when editing models and update the bundled Kiln 3D engine and skill references. (#102 by @oneo-me)
