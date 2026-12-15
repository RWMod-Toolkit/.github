# Rusted-Warfare Mod Toolkit

**为AI准备的强大且易用的铁锈战争模组编辑器。** 你可以和 AI Agent 一起写单位、画像素部件、检查动画，再让模拟器复现游戏里的行为。所有编辑和预览都在本地进行。

An open-source **Rusted Warfare mod editor** for creators and AI agents. Edit INI files, draw pixel art, preview animations and effects, and trace game logic with the CLI or MCP.

**[下载最新版本](https://github.com/RWMod-Toolkit/rwmod-toolkit/releases/latest)** · [安装与使用](https://github.com/RWMod-Toolkit/rwmod-toolkit#readme) · [50 个教学示例](https://github.com/RWMod-Toolkit/rwmod-toolkit/blob/main/examples/catalog.json) · [56 套进阶配方](https://github.com/RWMod-Toolkit/rwmod-pattern-library/blob/main/catalog.json)

## 在工作台里看单位动起来

[RWMod Visual](https://github.com/RWMod-Toolkit/rwmod-visual) 直接读取单位的 INI 和贴图。拖动时间轴可以停在某次落脚、机翼收拢或电光散开的瞬间，检查分件位置和关键帧。

| 工程机甲 · 行走预览 | 实验型蜘蛛 · 多腿动画 |
| :---: | :---: |
| ![工程机甲四足交替行走，底部显示移动时间轴和位移读数](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/engineer-walk.gif) | ![实验型蜘蛛播放 dance 动画，多个腿部轨道的关键帧随时间轴依次到达](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/spider-dance.gif) |
| 没有单独的行走动画时，也能根据腿部参数预览迈步和落脚。 | 选择 `dance`，对照多条腿的关键帧，检查抬腿与回位的先后顺序。 |
| **两栖喷气机 · 下潜变形** | **闪电 · 特效播放** |
| ![两栖喷气机播放 dive 动画，两侧部件沿各自轨道收拢](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/jet-dive.gif) | ![效果编辑器循环播放 lightningShock，蓝色电弧逐帧扩散消失](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/lightning.gif) |
| 在 `dive` 时间轴上检查左右两个部件的位置与对称性。 | 在效果编辑器里单独播放 `lightningShock`，观察电弧出现、扩散与消失。 |

以上 GIF 录自 **RWMod Visual v0.4.0** 工作台，使用《铁锈战争》原版素材。闪电片段放慢播放，便于观察短暂的变化。预览展示配置的视觉表现，触发时机和实际行为可用[模拟器](https://github.com/RWMod-Toolkit/rwmod-simulator)验证。游戏素材归原权利人所有，本项目为非官方工具。

### 从参考色到分件装配

在像素画板中打开机身贴图，再从机身和涡轮两张图提取参考色。下图将 20 种颜色聚成 12 色，右侧会列出色板外像素的位置和数量。作者可以保留原色，也可以让 Agent 按坐标逐个检查。

![像素画板实拍，左侧为实验型飞行器机身，右侧显示合成整图、12 色参考色板和色板外像素](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/pixel-board.png)

- **绘制分件**　机身、旋转部件和腿脚可放在独立图层或画板上，移动锚点时同步查看装配。简单单位只画本体即可。
- **调整动作**　用洋葱皮对照前后帧，比较局部差异，或并排试画几套方案。修改可以撤回，定稿后可导出透明 PNG 或帧图集。
- **检查贴图**　查看透明度、队伍色、贴花和挂点。需要时清理透明像素的隐藏颜色，或用 pixel-art-fixer 修复像素网格。

## 从哪里开始

[下载页](https://github.com/RWMod-Toolkit/rwmod-toolkit/releases/latest)提供四种安装包。想直接体验上面的工作台，Windows x64 用户可以选择 **Ultimate**。只用编辑器和知识库时，选择 **Agent**。

| 安装包 | 适用场景 | 包含内容 |
| --- | --- | --- |
| Core | 已有自己的规范库，主要做静态编辑 | CLI、MCP、技能和示例 |
| Agent | 让 Agent 查写法、改配置和检查引用 | Core、基础知识库和进阶配方 |
| Pro · Windows x64 | 复现游戏行为、验证场景 | Core、基础知识库和模拟器 |
| Ultimate · Windows x64 | 画图、编辑、追踪与仿真一起使用 | Pro、进阶配方、视觉扩展和 CodeGraph |

安装 Node.js 22.13 或更高的 22.x 版本，把安装包解压到独立目录，避免自动识别到上层尚未构建的扩展源码。在包含 `rwmod.mjs` 的目录打开 PowerShell。先用随包工程做一次只读检查。

```powershell
$project = ".\examples\tutorial-foundations"
node .\rwmod.mjs project summary --project $project --json
node .\rwmod.mjs project diagnose --project $project --json
```

使用 Ultimate 或已接入视觉扩展时，运行下面的命令打开工作台。要查看自己的单位，把 `$project` 换成对应的模组目录。

```powershell
node .\rwmod.mjs project visual serve --project $project --json
```

### 让 AI Agent 协助创作

按[主仓说明](https://github.com/RWMod-Toolkit/rwmod-toolkit#readme)接入技能或 MCP 后，可以从这样的任务开始。

> 找到巡逻单位的移动速度是在哪一层模板定义的。只调整这个单位，保留同模板其他单位的速度。给我看看修改后的行走预览，并检查有没有新的引用错误。

工具包能追踪字段来源、预演批量变更、按条件同步关联字段并保留回滚记录。需要判断一个动作为何没有执行时，模拟器可以按 Tick 检查条件、队列和资源变化。

## 六个项目

| 仓库 | 可以用它做什么 |
| --- | --- |
| [rwmod-toolkit](https://github.com/RWMod-Toolkit/rwmod-toolkit) | 扫描模组、编辑 INI、检查引用、同步配置、回滚与打包，提供 CLI、MCP 和 Agent 技能。 |
| [rwmod-visual](https://github.com/RWMod-Toolkit/rwmod-visual) | 绘制与装配像素分件，预览步态、关键帧、贴花和特效，导入游戏画面对比。 |
| [rwmod-simulator](https://github.com/RWMod-Toolkit/rwmod-simulator) | 启动图形沙盒或无头场景，追踪判断和行动结果，执行断言。 |
| [codegraph-rwmod](https://github.com/RWMod-Toolkit/codegraph-rwmod) | 索引跨文件引用，追踪 `copyFrom` 继承和属性覆盖。 |
| [rwmod-knowledge-base](https://github.com/RWMod-Toolkit/rwmod-knowledge-base) | 离线查询属性分区、值类型、版本和示例。 |
| [rwmod-pattern-library](https://github.com/RWMod-Toolkit/rwmod-pattern-library) | 从可运行场景学习资源结算、消息、数组、载运与行动链。 |

## 参与贡献 · Contributing

发现问题时，请在对应仓库提交 Issue，附上工具版本、最小复现步骤、预期与实际结果。视觉问题可以附关键帧截图，仿真问题可以附精简的场景和日志。请先移除本机路径、凭据和无权公开的素材。

**欢迎提交 PR、完善文档、分享原创配方和贡献可复现的案例！** Contributions and pull requests are welcome.
