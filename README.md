# dsh-plugin-stardew-mcp

让 DeepSeek Harness 里的 AI 直接看进星露谷物语：读地点/时间/NPC/玩家状态、移动、用工具、种地、钓鱼、战斗、传送。安装这个插件等于把下面两半接线到宿主，工具以 `mcp__stardew__*` 出现。

## 两个前置（插件不含它们）

1. **SMAPI 侧桥**：`StardewValley-MCP` 的 `smapi-mod`，编译部署到游戏 `Mods\StardewMCPBridge`。游戏进世界后每 tick 写 `bridge_data.json`，标题界面不会写。
2. **MCP 侧服务器**：`mcp-server`（打包名 `stardew-mcp-bridge`），`npm install && npm run build`，产物 `build\index.js`。依赖 Windows 上已装的 Node（`C:\Program Files\nodejs\node.exe`）。

## 路径

`cordis.patch.yml` 里写死了本机路径，换机器改这三处：

- `args[0]` — `build\index.js` 的绝对路径
- `STARDEW_BRIDGE_PATH` — `Mods\StardewMCPBridge\bridge_data.json`
- `STARDEW_ACTION_DIR` — `Mods\StardewMCPBridge\actions`

## 验证

游戏进存档后调 `stardew_get_state`：返回 `location` / `time` / `player` / `npcs` 即通。返回 `Bridge file not found` 说明游戏没在运行，或桥没部署。

## 说明

- 上游：`StardewValley-MCP`（SMAPI mod + Node MCP server）。本包只是**配置层**：不含服务器代码，负责把宿主接到你的服务器实例上。
- 星露谷 1.6.15 + SMAPI 4.5.2 实测可用。
