# 更新日志

本文件记录本项目所有重要变更。格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/spec/v2.0.0.html)。

English changelog: [CHANGELOG.md](CHANGELOG.md).

## [0.5.1] - 2026-12-14

### 新增

- **控制Ai单位** —— 在 **遭遇战 → 游戏选项** 面板新增一个勾选框（默认关闭）。
  开启后，玩家可以选中并指挥电脑（AI）阵营的单位，包括坦克、飞机、步兵、
  防御建筑和船只；即使玩家处于观察者状态也同样生效。关闭时无法控制 AI 单位，
  游戏行为与原来完全一致。
  - 该开关属于对局规则，经由
    `SessionOptions → SkirmishLaunchOptions → GameOptions → ScenarioSession` 传递，
    因此在联机对局中各玩家保持一致。
  - 电脑阵营的判定条件为 `!is_human && !player_control && !multiplay_passive`，
    刻意排除了中立、平民和被动阵营，避免误控地图上的平民建筑。
  - 防御建筑需要单独处理：原版建筑分支对炮塔、光棱塔等返回"不可控制"，
    因此本开关开启时会对该分支做短路放行。
  - 已提供 13 种语言文案：简体中文、繁體中文、English、العربية、Deutsch、Español、
    한국어、Português (Brasil)、Русский、Svenska、ไทย、Türkçe、Tiếng Việt。

### 变更

- 将项目版本从 `0.5.0` 升级为 `0.5.1`，涉及所有工作区清单
  （`Cargo.toml`、`src/Cargo.toml`、`android/lib_main`、`android/lib_mappic`、
  `integrations/launcher/src-tauri`）以及对应的 `Cargo.lock` 文件。
