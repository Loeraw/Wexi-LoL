<p align="center">
  <img src="Assets/Wexi-AppIcon.png" alt="Wexi LoL logo" width="128" height="128">
</p>
<h1 align="center">Wexi LoL</h1>
<p align="center"><strong>League of Legends companion overlay for macOS</strong></p>
<p align="center">英雄联盟 macOS 游戏内辅助悬浮工具</p>

<p align="center">
  <a href="https://loeraw.github.io/Wexi-LoL/"><img src="https://img.shields.io/badge/Website-Wexi%20LoL-6D28D9" alt="Wexi LoL website"></a>
  <a href="https://www.apple.com/macos/"><img src="https://img.shields.io/badge/macOS-13%2B-000000?logo=apple" alt="macOS 13+"></a>
  <a href="https://www.swift.org/"><img src="https://img.shields.io/badge/Swift-5.9-F05138?logo=swift&amp;logoColor=white" alt="Swift 5.9"></a>
  <a href="https://github.com/Loeraw/Wexi-LoL/releases/tag/v0.6.3"><img src="https://img.shields.io/badge/release-v0.6.3-D26A3A" alt="Release v0.6.3"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="MIT License"></a>
</p>

## 下载 / Download

<p align="center">
  <a href="https://github.com/Loeraw/Wexi-LoL/releases/download/v0.6.3/Wexi.LoL-0.6.3.dmg">
    <img src="https://img.shields.io/badge/DOWNLOAD-LATEST-D2A53A?style=for-the-badge&amp;labelColor=555555" alt="Download latest Wexi LoL DMG">
  </a>
</p>

当前安装包使用本地 ad-hoc 签名，尚未经过 Apple 公证。macOS 首次打开时可能显示安全提示，可前往“系统设置 → 隐私与安全性”选择“仍要打开”。

The current build uses a local ad-hoc signature and has not been notarized by Apple. On first launch, macOS may block the app. Open **System Settings → Privacy & Security** and choose **Open Anyway**.

Wexi LoL 是一款原生 macOS 英雄联盟游戏内辅助悬浮工具，提供海克斯评级、技能加点提示、目标计时、出装推荐和对局玩家资料。

Wexi LoL is a native macOS companion overlay for League of Legends. It provides augment ratings, skill-up suggestions, objective timers, item-build recommendations, and player scouting.

<p align="center"><a href="https://loeraw.github.io/Wexi-LoL/"><strong>官方网站 / Official website</strong></a></p>

<p align="center">
  <img src="docs/images/wexi-modes-0.5.0.png" alt="Wexi LoL four-mode guide and recommended builds" width="900">
</p>
<p align="center"><em>四模式攻略、推荐出装与胜率 / Four-mode guides, recommended builds, and win rates</em></p>

### 游戏内实拍 / Live in-game overlays

<p align="center">
  <img src="docs/images/wexi-rift-overlay-0.6.0.png" alt="Wexi LoL Rift build, objective timer, and adaptive jungle route overlays" width="900">
</p>
<p align="center"><em>峡谷出装、目标计时与自适应打野路线 / Rift builds, objective timers, and adaptive jungle routes</em></p>

<p align="center">
  <img src="docs/images/wexi-augment-overlay-0.6.0.png" alt="Wexi LoL augment ratings with pick rate and win rate" width="900">
</p>
<p align="center"><em>海克斯评级、选用率与胜率 / Augment ratings, pick rate, and win rate</em></p>

## 功能 / Features

| 功能 | 中文 | English |
| --- | --- | --- |
| 海克斯评级 | 识别三选一海克斯卡片，并在对应位置显示 S / T1–T5 评级、选用率和胜率 | Recognizes the three augment choices and displays S / T1–T5 ratings, pick rate, and win rate in place |
| 技能加点 | 根据当前英雄、等级和已分配技能点提示下一次 Q/W/E/R 加点 | Suggests the next Q/W/E/R upgrade from the champion, level, and current ranks |
| 目标计时 | 显示峡谷史诗目标刷新时间，并在大乱斗小地图上显示血包倒计时 | Tracks Rift epic objectives and shows ARAM health-relic countdowns on the minimap |
| 出装推荐 | 显示 OP.GG 主流三件套、胜率、选用率和下一件装备；游戏内面板可随时收起和恢复 | Shows popular OP.GG three-item builds, win rate, pick rate, and the next item; the in-game panel can be collapsed and restored |
| 推荐符文 | 主界面在当前模式提供符文数据时，显示 OP.GG 最常用的完整符文页、选用率、胜率和场次 | When the selected mode provides rune data, shows the most popular complete OP.GG rune page, pick rate, win rate, and games |
| 模式面板 | 主界面按排位、大乱斗混乱、极地大乱斗和斗魂竞技场分别展示攻略；斗魂海克斯根据胜率与样本生成评级 | Separate guide panels for Ranked, ARAM: Mayhem, ARAM, and Arena; Arena augment tiers are calculated from win rate and sample size |
| 玩家资料 | 自动识别当前区服，在 Loading 时读取本局 10 名玩家的段位、胜率和最近 5 场 W/L；排位 Tab 面板还显示前三常用英雄及使用率 | Auto-detects the current region and loads rank, win rate, and recent W/L for all 10 players; Ranked Tab panels also show each player's top three champions and usage rates |
| 分辨率适配 | Loading 与 Tab 玩家卡片优先跟随 OCR 识别到的实际位置；小地图 Overlay 自动检测实际边框和尺寸；超宽屏使用居中 16:9 区域，并可按分辨率保存布局 | Loading and Tab player cards follow OCR-detected positions; minimap overlays detect its actual bounds and size; ultrawide layouts use a centered 16:9 region with layouts saved per resolution |
| 更新与诊断 | 启动、重新打开主窗口及持续运行期间检查 GitHub Release 新版本；设置页可复制不含截图、OCR 文字或玩家名称的诊断信息 | Checks GitHub Releases at launch, when the main window is reopened, and periodically while running; Settings can copy diagnostics that exclude screenshots, OCR text, and player names |
| 布局编辑器 | 预览并分别拖动、缩放五类 Overlay，独立调整透明度，按游戏窗口分辨率保存或恢复默认布局 | Preview, move, resize, and adjust opacity for five overlay groups, with layouts saved per game-window resolution |
| 排位赛前分析 | Loading 界面汇总双方平均胜率、近期胜场和常用英雄匹配，并显示技能优先级与两条出装分支 | Ranked loading screen summarizes team win rates, recent form, comfort picks, skill priority, and two build paths |
| 个人赛后复盘 | 仅在本机记录自己的 KDA、补刀、视野与时长，显示最近十局趋势；可选择使用自己的兼容 OpenAI API 生成 AI 建议，密钥存入 macOS Keychain | Locally records only your KDA, CS, vision, and duration, shows a ten-game trend, and can optionally generate advice with your own OpenAI-compatible API; the key is stored in macOS Keychain |
| 打野路线 | 在设置中开启后，游戏内面板可选择蓝/红起手、全清、三级抓人或反向入侵。关闭开关会同时隐藏路线和面板，可回到设置重新开启。路线会适配阵营与小地图尺寸，并在首轮刷野完成后自动收起 | Enable jungle routes in Settings, then use the in-game panel to choose a Blue or Red start, full clear, level-three gank, or reverse invade. Turning the feature off hides both the route and the panel. You can turn it back on in Settings. Routes adapt to team and minimap size and close after the first clear. |
| 选人自动配置 | 可选地在排位或普通大乱斗选人阶段应用对应模式的 OP.GG 推荐符文和召唤师技能；只维护一个 Wexi LoL 符文页并保留后续手动修改 | Optionally applies mode-specific OP.GG runes and summoner spells during Ranked or regular ARAM champ select; maintains one Wexi LoL rune page and preserves later manual changes |
| 多语言界面与识别 | Wexi 界面可选择 12 种语言；游戏客户端语言可独立选择 15 种，并加载对应 OP.GG 海克斯名称与 Vision OCR | Choose from 12 Wexi interface languages and independently select one of 15 game-client languages for localized OP.GG augment names and Vision OCR |

正常提示窗口支持鼠标穿透，不会阻止点击技能或海克斯卡片；只有明确显示的收起/恢复按钮接收鼠标点击。游戏进入后台时，提示会自动隐藏。

Normal overlay hints ignore mouse input, so they do not block skills or augment cards; only visible collapse/restore controls accept clicks. Hints hide automatically when the game is no longer in the foreground.

## 系统要求 / Requirements

- macOS 13 Ventura 或更新版本 / macOS 13 Ventura or later
- 画面识别功能需要 macOS 14 或更新版本 / Screen recognition requires macOS 14 or later
- League of Legends macOS 客户端 / League of Legends for macOS
- 海克斯、出装和玩家资料需要网络连接 / Internet access for augment, build, and player data
- Xcode / Swift 5.9 仅在从源码构建时需要 / Xcode and Swift 5.9 are required only when building from source

## 安装与权限 / Installation and Permissions

1. 下载并打开 DMG，将 **Wexi LoL.app** 拖入 Applications。
2. 首次运行时，根据 macOS 提示允许 Wexi LoL 使用屏幕录制权限。
3. 如果系统阻止启动，请在“系统设置 → 隐私与安全性”中选择“仍要打开”。
4. 设置窗口可以最小化到程序坞，也可以从菜单栏的 Wexi LoL 图标重新打开。

1. Download and open the DMG, then drag **Wexi LoL.app** into Applications.
2. On first launch, allow Screen Recording when macOS asks for permission.
3. If macOS blocks the app, open **System Settings → Privacy & Security** and select **Open Anyway**.
4. The settings window can be minimized to the Dock or reopened from the Wexi LoL menu-bar icon.

屏幕录制只用于读取前台英雄联盟游戏窗口中的技能栏、海克斯选择和 Tab 计分板。应用不会保存或上传截图。

Screen Recording is used only to read the foreground League of Legends window for the skill bar, augment choices, and Tab scoreboard. The app does not save or upload screenshots.

## 使用 / Usage

### 海克斯与技能 / Augments and Skills

- 海克斯三选一出现时，评级、选用率和胜率会显示在对应卡片附近。刷新单张卡片时，未刷新的识别结果会保留。
- 有可用技能点时，应用会在推荐的 Q/W/E/R 升级位置显示提示。
- 如果技能位置无法自动识别，可在设置中选择“校准技能＋位置”，拖动四个标记后按 Option-Command-K 保存。
- “Wexi 语言”控制应用界面和攻略显示；“游戏客户端语言”应选择与英雄联盟客户端一致的语言，以加载对应海克斯名称供 OCR 匹配。
- 游戏客户端识别支持简体中文、繁体中文、英语、韩语、日语、法语、德语、西班牙语、葡萄牙语、俄语、土耳其语、波兰语、意大利语、泰语和越南语。

- When three augment choices appear, the rating, pick rate, and win rate are placed near their matching cards. Rerolling one slot preserves the unchanged results.
- When a skill point is available, the app shows a recommendation over the corresponding Q/W/E/R upgrade position.
- If automatic skill placement fails, choose **Calibrate skill + positions**, move all four markers, and press Option-Command-K to save.
- **Wexi language** controls the app interface and guide display. Set **Game client language** to the language used by League so Wexi can load matching augment names for OCR.
- Game-client recognition supports Simplified Chinese, Traditional Chinese, English, Korean, Japanese, French, German, Spanish, Portuguese, Russian, Turkish, Polish, Italian, Thai, and Vietnamese.

### 目标计时 / Objective Timers

- 召唤师峡谷使用 Riot 本地事件计算小龙、远古巨龙、先锋和纳什男爵时间。
- 大乱斗中按住 Tab 约一秒可读取游戏计分板上的血包时间；松开后，倒计时继续显示在小地图中的血包位置。

- On Summoner's Rift, Riot local events are used to calculate dragon, Elder Dragon, Rift Herald, and Baron timers.
- In ARAM, hold Tab for about one second to read the scoreboard's health-relic timers. After Tab is released, countdowns continue at their minimap locations.

### 出装推荐 / Recommended Builds

- 游戏内出装面板根据已购买的核心装备匹配 OP.GG 主流三件套，并标出下一件装备。
- 点击面板右上角箭头可以收起；收起后点击小装备图标即可恢复。主面板仍保持鼠标穿透。

- The in-game build panel matches completed core items to a popular OP.GG three-item route and marks the next item.
- Use the top-right arrow to collapse it, then click the small item icon to restore it. The main panel continues to ignore mouse input.

### 选人自动配置 / Champ-select Setup

- 主界面会在当前模式提供符文数据时显示推荐符文、选用率、胜率和样本数；将鼠标停在图标上可查看符文名称。
- 在设置中可分别开启“自动应用推荐符文”和“自动应用推荐召唤师技能”；两项默认关闭。
- Wexi 通过 League Client 本机接口识别英雄与分路，并加载 OP.GG 全球推荐。
- 排位按英雄和分路读取符文；普通极地大乱斗读取独立的 ARAM 符文数据，不共用排位缓存。海克斯大乱斗和斗魂竞技场不显示符文。
- 应用只发生一次，之后玩家在本轮选人中的手动修改不会被覆盖。
- Wexi 只维护一个以 `Wexi LoL - 英雄名` 命名的符文页；换英雄时替换内容和名称，不删除玩家自己的页面。
- 设置中可选择闪现使用 D 或 F，另一个推荐召唤师技能会自动放到另一按键。

- When the selected mode provides rune data, the main screen shows recommended runes, pick rate, win rate, and sample size; hover an icon to see its name.
- Settings provides separate opt-in switches for recommended runes and summoner spells; both are off by default.
- Wexi detects the champion and assigned role through the local League Client interface and loads the global OP.GG recommendation.
- Ranked recommendations use the champion and assigned role; regular ARAM uses its own rune data and never shares the Ranked cache. ARAM: Mayhem and Arena do not show rune recommendations.
- The recommendation is applied once, so later manual changes during the same champ select are preserved.
- Wexi maintains one rune page named `Wexi LoL - Champion`; switching champions replaces its contents and localized name without deleting player-created pages.
- Settings lets you place Flash on D or F; the other recommended summoner spell is assigned to the remaining key.

### 对局玩家 / Player Scouting

- Loading 界面只读取一次当前 10 名玩家的公开 OP.GG 资料，并缓存在本局内存中。
- 应用会自动读取英雄联盟客户端的区服；如果未能识别，可在设置中手动选择 NA、ME、EUW、EUNE、OCE、KR、JP、BR、LAS、LAN、RU、TR、SEA、TW 或 VN。
- 进入游戏后资料自动隐藏；只有按住物理 Tab 键时才显示缓存，不会重复请求 OP.GG。
- 排位模式的 Tab 玩家卡片还会显示该玩家前三常用英雄，以及各英雄占本赛季排位场次的比例。
- 绿色 W 表示胜利，红色 L 表示失败。

- The loading screen fetches public OP.GG profiles for the 10 current players once and keeps them in an in-memory match cache.
- The app detects the League client region automatically. If detection is unavailable, Settings lets you choose NA, ME, EUW, EUNE, OCE, KR, JP, BR, LAS, LAN, RU, TR, SEA, TW, or VN manually.
- Profiles hide after the game starts and reappear from cache only while the physical Tab key is held. OP.GG is not requested again.
- Ranked Tab cards also show each player's top three champions and their share of the player's ranked games this season.
- Green **W** means win; red **L** means loss.

## 数据来源与隐私 / Data Sources and Privacy

- 英雄、等级、技能、装备和目标事件来自 Riot 本机游戏接口；可选的选人自动配置使用 League Client 本机接口。
- 海克斯评级、技能顺序、出装、符文、召唤师技能和公开玩家资料来自 [OP.GG](https://op.gg/) 公共页面。
- 玩家资料会根据自动识别或手动选择的区服访问对应的 OP.GG 页面。
- 应用不读取游戏进程内存、不注入游戏、不自动点击、不自动选卡或加点。只有玩家主动开启时，才会通过本机 League Client 接口更新 Wexi LoL 符文页或召唤师技能。
- 玩家资料仅保存在本局内存缓存中，不写入磁盘。
- 本机诊断状态保存在 `~/Library/Application Support/WexiLoL/status.json`，不包含截图、完整 OCR 文本或玩家身份。

- Champion, level, skill, item, and objective-event data comes from Riot's local game APIs; optional champ-select setup uses the local League Client interface.
- Augment ratings, skill orders, builds, runes, summoner spells, and public player profiles come from public [OP.GG](https://op.gg/) pages.
- Player scouting uses the OP.GG page for the automatically detected or manually selected region.
- The app does not read game-process memory, inject into the game, click automatically, choose augments, or spend skill points. Only when explicitly enabled does it update the Wexi LoL rune page or summoner spells through the local League Client interface.
- Player profiles remain only in the current match's in-memory cache and are not written to disk.
- Local diagnostics are stored at `~/Library/Application Support/WexiLoL/status.json` and do not include screenshots, full OCR text, or player identities.

## 从源码构建 / Build from Source

项目使用 Swift Package Manager，没有第三方包依赖。

The project uses Swift Package Manager and has no third-party package dependencies.

```sh
git clone https://github.com/Loeraw/Wexi-LoL.git
cd Wexi-LoL
./script/build_and_run.sh --verify
```

运行测试 / Run tests:

```sh
swift test
```

生成 DMG 和源码包 / Build the DMG and source archive:

```sh
./script/package_dmg.sh
./script/package_source.sh
```

当前测试套件包含 74 项测试，其中五项公共网页冒烟测试需要单独提供本地 fixture。

The current suite contains 74 tests. Five public-page smoke tests require optional local fixtures.

## 已知限制 / Known Limitations

- OP.GG 页面结构改变或网络异常时，对应功能可能暂时不可用。
- Overlay 会根据 OCR 锚点、游戏窗口尺寸和宽高比自动适配；Riot 界面变化或极端 HUD 缩放仍可能影响识别。
- 评级是英雄的静态统计评级，不会根据本局装备或已选海克斯重新计算。
- 当前 DMG 未使用 Apple Developer ID 签名或公证。

- OP.GG page changes or network failures may temporarily disable related features.
- The overlay adapts using OCR anchors, game-window size, and aspect ratio; Riot UI changes or extreme HUD scaling can still affect recognition.
- Ratings are static champion statistics and are not recalculated from the current build or selected augments.
- The current DMG is not signed with an Apple Developer ID or notarized.

## 致谢与数据归属 / Credits and Data Attribution

Wexi LoL 的英雄专属海克斯评级、技能顺序、推荐出装以及公开玩家资料以 [OP.GG](https://op.gg/) 公共页面提供的数据为来源。海克斯大乱斗的全局海克斯胜率、选取率和样本数来自 [HexMayhem](https://hexmayhem.com/augments)。感谢这些站点为英雄联盟玩家社区提供统计数据与对局信息。

OP.GG 名称、品牌及相关内容归其各自权利人所有。Wexi LoL 是独立的开源项目，与 OP.GG 不存在隶属、合作、赞助、授权或认可关系。

Wexi LoL uses public [OP.GG](https://op.gg/) pages for champion-specific augment ratings, skill orders, recommended builds, and public player profiles. Global ARAM: Mayhem augment win rates, pick rates, and sample sizes come from [HexMayhem](https://hexmayhem.com/augments). We thank these sites for providing statistics and match information to the League of Legends community.

The OP.GG name, brand, and related content belong to their respective owners. Wexi LoL is an independent open-source project and is not affiliated with, partnered with, sponsored by, authorized by, or endorsed by OP.GG.

## 许可证 / License

本项目采用 [MIT License](LICENSE)。

This project is available under the [MIT License](LICENSE).

## 声明 / Disclaimer

Wexi LoL 与 Riot Games 没有隶属、授权或认可关系。League of Legends、Riot Games 及其相关资产属于各自权利人。

Wexi LoL is not endorsed by Riot Games and does not reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
