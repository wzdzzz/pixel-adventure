# 云荒问道 · Pixel Adventure

使用 Phaser 3 和 Vite 构建的像素风仙侠开放世界动作 RPG。
所有美术（像素贴图）与音频（音效、音乐）均由代码程序化生成，仓库内不含任何外部美术/音频资源。

## 技术栈

- **引擎**: Phaser 3 (Arcade Physics)
- **构建**: Vite 5
- **语言**: ES Modules (vanilla JS)
- **世界生成**: simplex-noise 程序化地形 + chunk 流式加载
- **音频**: Web Audio API 实时合成
- **测试**: Playwright 浏览器冒烟测试

## 快速开始

```bash
pnpm install
pnpm dev        # http://localhost:3000
pnpm build      # 生产构建
```

运行冒烟测试（首次需先安装浏览器）：

```bash
pnpm test:browser:install
pnpm test:smoke
```

## 操作

| 按键 | 功能 |
|------|------|
| WASD / 方向键 | 8 方向移动 |
| 鼠标左键 | 普通攻击（朝鼠标方向） |
| 1-4 | 技能 |
| F1-F4 | 物品快捷栏 |
| E | 与 NPC / 宝箱 / 地标交互 |
| C / B / X / L / T | 角色 / 行囊 / 传承 / 游历录 / 同行 面板 |
| Tab | 打开面板（默认角色页） |
| M | 世界舆图 |
| F | 浏览器全屏切换 |
| Esc | 关闭面板 / 返回主菜单 |

## 已实现功能

### 世界
- 程序化开放世界：多生态群系 + chunk 流式加载/卸载，怪物状态跨 chunk 快照保存
- 世界舆图 + 战争迷雾
- 世界地标（神殿/祭坛/石碑，一次性增益）、普通/稀有宝箱
- 秘境：大世界洞口进入的手工副本（如「试炼洞窟」）

### 战斗
- 三职业：体修 / 剑修 / 术修，各自独立技能组与资源（罡气 / 剑意 / 灵力）
- 属性引擎：base → bonus(%) → flatBonus → 派生属性，带缓存失效
- 敌人技能驱动 AI：巡逻 ↔ 追击 → 前摇 → 释放 → 收招；近战/远程/冲锋/范围四类技能
- Boss 战：顶部血条、HP 阈值分阶段狂暴、专属音乐
- 状态效果、I-Frames、显式声明的僵直/击退、战斗浮字与受击反馈

### 成长与装备
- 等级、属性点、天赋树
- 装备实例化：6 档品质（含神器）+ 词条池 + 强化 +0~+15
- 洗练 / 神圣洗练、孔位与 4 色宝石合成、触发型词条（命中/击杀/施法/暴击）
- 装备制作配方 + 套装（2/4/6 件效果）

### NPC 与叙事
- 数据驱动的对话树、NPC 记忆、阵营声望
- 商店（折扣 + 刷新）、训练师（学技能 / 重置天赋）
- 伙伴系统：招募名册 + 单人出战，跟随/坚守/激进/防御姿态
- 任务与赏金：事件驱动追踪，支线可接、主线四幕链式解锁
- 序章引导、主线结局与通关画面

### 系统
- 3 槽位存档（元数据预览、30 秒自动存档、老档迁移）
- 程序化音频：事件驱动音效 + 战斗/环境/Boss 音乐状态机，三级音量

## 项目结构

```
src/
├── main.js          # 入口
├── config/          # 全局配置、主题文案、UI 主题
├── assets/          # 程序化像素纹理生成
├── core/            # 系统注册
├── data/            # 纯数据：职业/技能/敌人/物品/词条/任务/NPC/音效 ...
├── systems/         # Stats / SkillEngine / LootEngine / QuestSystem / AudioEngine ...
├── entities/        # Actor → Player / Enemy / NPC / CombatNPC ...
├── world/           # WorldGenerator / ChunkManager / 秘境构建
├── managers/        # 交互、关卡构建
├── ui/              # 对话/商店/训练师等面板
└── scenes/          # Boot / MainMenu / MainGame / UI / Panel / WorldMap / Victory ...
```

依赖方向：Data ← Systems ← Entities ← Scenes，系统间通过 Phaser 事件解耦。
详细架构见 [docs/architecture.md](docs/architecture.md)，各模块文档见 [docs/modules/](docs/modules/)。

## 许可证

[MIT](LICENSE)
