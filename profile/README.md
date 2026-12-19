# Rusted-Warfare Mod Toolkit

**为AI准备的强大且易用的铁锈战争模组编辑器。** 你可以和 AI Agent 一起写单位、画像素部件、检查动画，再让模拟器复现游戏里的行为。所有编辑和预览都在本地进行。AI agent能使用此工具包所有功能，所有的功能agent都能自动帮你编写、测试、维护、修改、调整、画图、生图、修图、改图。

**新手从这里开始**　先把下面的安装提示词和你下载的压缩包交给 Agent。即使没写过 INI，也可以先让它打开示例，带你看懂一个单位，再试着改一项属性。

An open-source **Rusted Warfare mod editor** for creators and AI agents. Edit INI files, draw pixel art, preview animations and effects, and trace game logic with the CLI or MCP.

**[下载最新版本](https://github.com/RWMod-Toolkit/rwmod-toolkit/releases/latest)** · [安装与使用](https://github.com/RWMod-Toolkit/rwmod-toolkit#readme) · [50 个教学示例](https://github.com/RWMod-Toolkit/rwmod-toolkit/blob/main/examples/catalog.json) · [56 套进阶配方](https://github.com/RWMod-Toolkit/rwmod-pattern-library/blob/main/catalog.json)

## 让AI agent安装此工具包

第一次做模组？在[下载页](https://github.com/RWMod-Toolkit/rwmod-toolkit/releases/latest)选一个压缩包。**推荐 Windows x64 用户下载 Ultimate 完整版**，内含全部编辑、知识、视觉、模拟器和工程图功能。只想让 AI 帮你写配置、查属性，选 **Agent**。

把压缩包的路径发给能访问本地文件的 AI，复制下面这段话就可以开始。

```text
帮我解压这个工具包，按包内 README.md 安装到当前的 harness（我现在用的 AI 工作环境）。
先检查运行环境和已有配置，用独立目录安装，保留我现有的技能和 MCP 设置。
按当前环境支持的方式接入工具包，检查可用扩展，用随包示例做一次只读诊断。
安装完毕后，用新手能听懂的话告诉我这个工具包具体能做什么、哪些功能已经可以用。
带我做第一个练习：找出示例单位的生命值来自哪里，先不要修改我的正式模组。
```

如果你还没有模组，就从示例开始。看完 AI 找到的字段后，试着说「把这个单位的生命值增加 100，保留同模板其他单位的数值，给我看改动前后的对比」。想自己运行命令，可看下方的[安装包与命令行](#安装包与命令行)。

## 在工作台里看单位动起来

[RWMod Visual](https://github.com/RWMod-Toolkit/rwmod-visual) 直接读取单位的 INI 和贴图，并用真实引擎行为精准模拟还原代码和效果真实运行在游戏中的样子。左侧切换工具，中央看装配效果，底部拖动时间轴。点击动图可放大查看。

| **Agent 自己画 · 逐层生成机体** | **行走 · 工程机甲** |
| :---: | :---: |
| ![Agent 在像素画板中逐层绘制虫族坦克并播放三帧动画](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/agent-draw.gif) | ![左侧单位预览工具，工程机甲四足交替移动，下方显示时间轴和位移](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/engineer-walk.gif) |
| Agent 调用 `pixel-board`，从透明画布开始画足肢、履带和鞘翅，最后播放 3 帧动作。 | 没有单独的行走动画也能查看迈步过程。对照脚部挂点和位移读数，检查落脚是否协调。 |
| **变形 · 两栖喷气机** | **特效 · 电弧逐帧扩散** |
| ![单位预览中播放 dive，显示左右部件的两条关键帧轨道](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/jet-dive.gif) | ![效果编辑工具循环播放 lightningShock，显示预览和播放控件](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/lightning.gif) |
| 选中 `dive`，看左右部件何时收拢，再定位到对应关键帧。 | 选中 `lightningShock` 单独循环，慢放查看电弧的出现、扩散和消失。 |

上面是视觉工作台的界面录制。单位预览依据引擎规则采样，实际的触发时机、寻路和游戏状态需要在模拟器里验证。

### 把 AI 生图还原到像素网格

左侧是生图模型给出的 **1254 × 1254** 透明原稿。右侧是 Agent 在贴图工作台调用 pixel-art-fixer，按这张图的细节密度试出的 **160 × 160** 候选。可以同时检查轮廓、阴影、透明边缘和队伍色，再决定是否替换原稿。

![工作台对比 AI 生成的四足机体和重建像素网格后的候选图](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/pixel-repair.png)

这次重建去除了半透明过渡，腿部接缝和高光也有变化。160 × 160 只用于这个例子。你可以让 Agent 自动检测网格，保留原尺寸，或试几种尺寸再比较。生图调用当前环境已接入的生图工具，像素修复需配置 [pixel-art-fixer](https://github.com/Retro-Diffusion/pixel-art-fixer)。

### 一句话让 Agent 画图、装配、复核

> 先看我的参考图，提取一套色板。把机身和活动部件分层画，每完成一层就打开整图预览。检查有没有突兀的色块，再比较两种配色。保留草稿，导出分件 PNG 和装配预览给我看。

<details>
<summary>查看像素画板实拍 · 从两张参考图提取 12 色色板</summary>

![像素画板里用机身和涡轮提取参考色，右侧列出色板外像素](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/pixel-board.png)

工作台把 20 种原色聚成 12 色，右侧列出色板外像素的位置和数量。可以保留有意画出的高光，或让 Agent 检查局部差异。多画板联动能同时核对分件和合成整图，洋葱皮用于对比相邻帧。

</details>

## 看 Agent 操作模拟器

[RWMod Simulator](https://github.com/RWMod-Toolkit/rwmod-simulator) 让 Agent 在游戏里操作单位、检查数值、追踪行动结果。三段 GIF 都录自 1.15 模拟器的图形沙盒。画面下方的操作字幕根据本次调用和断言记录添加，播放节奏为方便观察做了调整。

### 01　指挥中心生产模块化蜘蛛

![选中指挥中心，提交真实生产队列，完成后选择模块化蜘蛛](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/sim-factory.gif)

原版指挥中心默认没有这个生产选项。Agent 只在演示沙盒里临时加了入口，提交原版生产队列，核对扣除 **90,000** 资金，再调用快速完成。引擎产出 1 个模块化蜘蛛，Agent 选中它并观察它前往集结点。

### 02　每隔 0.1 秒放置一种单位

![Agent 在沙盒分两排放置十种原版单位，逐一显示名称并核对数量](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/sim-ten.gif)

按 100 毫秒间隔调度，从第一个到第十个单位相隔约 **0.901 秒**。脚本断言确认有 10 个不同的对象 ID、10 种单位，全部存活。GIF 放慢播放，方便逐个查看。

### 03　从放置到死亡，跟随一个单位

![Agent 放置等离子坦克，移动镜头放大，增加护盾，扣减生命值，移动并触发死亡](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/sim-change.gif)

放置并选中等离子坦克 → 镜头移到目标并放大至 **4.42 倍** → 护盾设为 **420** → 生命值从 **220** 降到 **85** → 下达移动指令并跟随 → 触发死亡，核对残骸。

录制脚本直接调用模拟器接口，镜头缩放与逐帧取景使用本次演示的本地辅助代码。左上角的 `AIs frozen` 表示暂停了游戏内电脑对手。

**全部都是agent自行操作**

## CodeGraph-RWMod · 沿配置关系找到改动点

假设你想改掉一团烟雾。搜索 `smoke` 能找到特效定义，但你还想知道谁引用它、哪些分区会继承这次变化。[CodeGraph-RWMod](https://github.com/RWMod-Toolkit/codegraph-rwmod) 把单位、分区、模板和引用建成本地关系图。Agent 可以沿关系查回文件名和原始配置键，再打开相关片段。

![从 INI 和模板建立关系图，由 smoke 反查 shell、main、clone 与 north](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/codegraph.svg)

在[这个公开样例](https://github.com/RWMod-Toolkit/codegraph-rwmod/blob/v0.8.0/fixtures/golden/project/mod/unit.ini)里，`shell` 引用 `smoke`，`main` 引用 `shell`。再往回查，可以看到 `clone` 和 `north` 两个分区复用 `main`。查清这些关系，才好决定是修改共享定义，还是只给一个使用方做局部覆盖。最终生效值可用 `project effective` 核对。

### 在一个复杂模组里查 500 个问题

比如要调整一个特效，你可能需要找出哪些单位引用它、定义来自哪份模板、改动还会影响哪些弹体。我们在一个真实模组的独立副本上，用三种方法回答同一批问题。

样本共 **545 个文件，5.99 MiB**。查询覆盖 205 份 INI 和 13 份模板，合计约 693 KiB、22,333 行、2,639 个分区。160 个可加载单位中，47 个直接继承多个文件。最长显式继承链跨 6 份文件，单个单位最多涉及 23 份文件。181 处特效定义共用 138 个名称，查找时需要区分不同模板中的同名特效。

![CodeGraph 与普通搜索对比。已建索引后热查询速度为预载全文的 38.2 倍，返回证据少用 3,430 Token，三种方法均答对 500 问](https://raw.githubusercontent.com/RWMod-Toolkit/.github/main/profile/media/codegraph-benchmark.svg)

**三种方法都答对了 500 问，逐题核对的 2,045 条关系全部相符。** 索引建好后，CodeGraph 完成整组查询用时 **12.25 ms**，预载全文匹配用时 **467.72 ms**。CodeGraph 返回的证据比文本匹配少 **7.2%** 的 Token。

| 查询任务 | 按需读文件 | 预载全文 | CodeGraph 已建索引 |
| --- | ---: | ---: | ---: |
| 单位反向引用 · 202 问 | 2,202.57 ms | 269.18 ms | **4.46 ms** |
| 模板与目录继承 · 160 问 | 84.07 ms | 15.17 ms | **1.71 ms** |
| 特效来源链 · 138 问 | 1,517.78 ms | 183.37 ms | **6.31 ms** |
| **合计 · 500 问** | **3,808.63 ms** | **467.72 ms** | **12.25 ms** |

首次建图实测 **3.22 秒**。只查一两处时，直接搜索往往更省时。连续追踪引用或反复修改模板时，Agent 可以复用索引，省去逐次扫描配置的时间。

<details>
<summary>查看各项 Token、准确率和测量方法</summary>

两种文本查询返回相同的命中原文。CodeGraph 输出带位置的引用关系，文件继承使用紧凑格式，每条路径在同一题中只写一次。单位反查多用 106 Token，继承和特效追踪合计节省 3,536 Token。

| 返回证据 | 文本匹配 Token | CodeGraph Token | 各方法完全答对题数 |
| --- | ---: | ---: | ---: |
| 单位反向引用 | 8,210 | 8,316 | 202 / 202 |
| 模板与目录继承 | 26,974 | 24,994 | 160 / 160 |
| 特效来源链 | 12,522 | 10,966 | 138 / 138 |
| **合计** | **47,706** | **44,276** | **500 / 500** |

- 使用 [CodeGraph-RWMod 源码 e578237](https://github.com/RWMod-Toolkit/codegraph-rwmod/commit/e5782370f4181acf9c875f381c5b2dc4586e4ce9) 的 SDK，文件继承批量复用 `rwmodFileGraph()` 快照。样本仅在本地测试，公开内容只包含脱敏统计。
- 在同一台 Windows 电脑、同一个 Node.js 22 常驻进程中，先预热一轮，再交替执行五轮。按需读取与预载全文使用相同的正则匹配。各项和整轮分别取中位数。表中不含首次建图、进程启动、预载文本（11.37 ms）或打开图并准备查询（18.88 ms）的时间。
- 用独立的工具包解析结果生成标准答案。逐题比较完整关系集合，多一条或少一条均判错。保留 97 道预期无结果的查询。另从紧凑文本还原并核对全部 1,410 条继承关系。
- 用 `o200k_base` 逐题统计返回的证据，不含提示词、工具封装或模型推理。结果只反映这一个模组的静态查询，未覆盖宏求值、游戏运行时行为或 Agent 最终回答的准确率。

</details>

## 安装包与命令行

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

## 六个项目

| 仓库 | 可以用它做什么 |
| --- | --- |
| [rwmod-toolkit](https://github.com/RWMod-Toolkit/rwmod-toolkit) | 扫描模组、编辑 INI、检查引用、同步配置、回滚与打包，提供 CLI、MCP 和 Agent 技能。 |
| [rwmod-visual](https://github.com/RWMod-Toolkit/rwmod-visual) | 绘制与装配像素分件，预览步态、关键帧、贴花和特效，导入游戏画面对比。 |
| [rwmod-simulator](https://github.com/RWMod-Toolkit/rwmod-simulator) | 启动图形沙盒或无头场景，追踪判断和行动结果，执行断言。 |
| [codegraph-rwmod](https://github.com/RWMod-Toolkit/codegraph-rwmod) | 索引跨文件引用，追踪 `copyFrom` 继承和属性覆盖。 |
| [rwmod-knowledge-base](https://github.com/RWMod-Toolkit/rwmod-knowledge-base) | 离线查询属性分区、值类型、版本和示例。 |
| [rwmod-pattern-library](https://github.com/RWMod-Toolkit/rwmod-pattern-library) | 从可运行场景学习资源结算、消息、数组、载运与行动链。 |

本页使用《铁锈战争》原版素材演示工具功能。游戏素材归原权利人所有，本项目为非官方工具。

## 参与贡献 · Contributing

发现问题时，请在对应仓库提交 Issue，附上工具版本、最小复现步骤、预期与实际结果。视觉问题可以附关键帧截图，仿真问题可以附精简的场景和日志。请先移除本机路径、凭据和无权公开的素材。

**欢迎提交 PR、完善文档、分享原创配方和贡献可复现的案例！** Contributions and pull requests are welcome.
