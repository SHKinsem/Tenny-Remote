# Tenny-Remote

Tenny 轮腿机器人独立横屏蓝牙遥控 Flutter App，基于 `esp-ble-link` 对象字典链路实现低延时行驶控制、腿高与俯仰调节、实时姿态遥测、软件回零、急停锁存与跳跃预留接口。

Dedicated landscape BLE remote control Flutter app for the Tenny wheel-leg robot, built on top of `esp-ble-link` (`packages/od_link`) and `universal_ble`.

## Tech Stack / 技术栈

- **UI Framework**: Flutter (Landscape-first mobile cockpit, `844 × 390` & `728 × 336` responsive baselines with `SafeArea`)
- **BLE Link Layer**: [`SHKinsem/esp-ble-link`](https://github.com/SHKinsem/esp-ble-link) (`packages/od_link` from branch `claude/od-link`)
- **BLE Transport**: [`universal_ble`](https://pub.dev/packages/universal_ble)

## Authoritative Docs / 核心文档

| Document | Purpose |
|---|---|
| [`docs/design-spec.md`](docs/design-spec.md) | 横屏哑光石墨灰工业 HUD 视觉令牌、交互与保护状态机、跳跃手势规范及 Flutter 模块交接结构 |
| [`docs/tenny-remote-ui-prototype.html`](docs/tenny-remote-ui-prototype.html) | 离线高保真交互原型（浏览器直接打开即可验证双拇指手感、姿态投影、急停锁存与抽屉布局） |
| [`docs/ble-protocol.md`](docs/ble-protocol.md) | Tenny BLE v1 端侧契约：GATT 服务/特征 UUID、对象字典 (`0x2000` / `0x2100` / `0x2200` / `0x2300`)、SDO/RPDO/TPDO 帧格式与错误码 |

## AI / Cloud Agent Workflow

本仓库面向 **OpenAI Codex Cloud** 等自动化开发代理开箱即用。开始实现前请先阅读 [`AGENTS.md`](AGENTS.md)，严格遵循视觉规范、协议契约与测试验证门禁。
