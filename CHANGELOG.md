# Changelog

All notable changes to this project are documented in this file. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

中文更新说明见 [CHANGELOG.zh-CN.md](CHANGELOG.zh-CN.md).

## [0.5.1] - 2026-12-14

### Added

- **Control AI Units** — a new checkbox in **Skirmish → Game Options** (default: off).
  When enabled, the player can select and command the AI houses' units, including tanks,
  aircraft, infantry, defensive buildings and naval vessels. This also works while the
  player is in observer state. When disabled, AI units cannot be controlled and the game
  behaves exactly as before.
  - The option is part of the match rules and is carried through
    `SessionOptions → SkirmishLaunchOptions → GameOptions → ScenarioSession`, so it stays
    consistent in network matches.
  - Control admission checks AI houses as `!is_human && !player_control && !multiplay_passive`,
    which deliberately excludes neutral, civilian and passive houses.
  - Defensive buildings needed a separate admission path: the original building branch
    returned "not controllable" for structures such as turrets and prism towers, so it is
    short-circuited when this option is on.
  - Localized into 13 languages: Simplified Chinese (`zh-CN`), Traditional Chinese (`zh-TW`),
    English, Arabic, German, Spanish, Korean, Portuguese (Brazil), Russian, Swedish, Thai,
    Turkish and Vietnamese.

### Changed

- Bumped the project version from `0.5.0` to `0.5.1` in all workspace manifests
  (`Cargo.toml`, `src/Cargo.toml`, `android/lib_main`, `android/lib_mappic`,
  `integrations/launcher/src-tauri`) and the corresponding `Cargo.lock` files.
