<h1 align="center">爆率手账 · DeltaLoot Mobile</h1>

<p align="center"><strong>《三角洲行动》安卓开箱统计与特勤处自动制造工具</strong></p>
<p align="center"><a href="https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.0">下载 v1.2.0 正式版</a>　·　<a href="docs/USAGE.md">使用指南</a>　·　<a href="docs/PRIVACY.md">权限与隐私</a>　·　<a href="CHANGELOG.md">版本沿革</a>　·　<a href="https://github.com/Qiuye945y/DeltaLoot-Mobile/issues">反馈问题</a></p>

[![爆率手账 v1.2.0 宣传片封面，点击下载 60 秒实机演示](docs/images/cover-v1.2.0.png)](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.0/DeltaLoot-Mobile-v1.2.0-Promo-1080p60.mp4)

**[下载 60 秒宣传片](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.0/DeltaLoot-Mobile-v1.2.0-Promo-1080p60.mp4)**　·　1080p / 60 fps / MP4 / 241 MB　·　[高清封面](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.0/DeltaLoot-Mobile-v1.2.0-Cover.png)

小米 15 实机演示了开箱记录、物品回查与制造收益榜。自动领取和队列续产部分使用流程动画。

今天搜了多少个保险箱，几箱出了金？工作台还有多久完工，下一轮该造什么？爆率手账把这两件事放在手机上完成。局内自动记录开箱，局后能逐条核对样本。离开对局后，可以按四站的完工时间领取产物，再按设好的队列续产。

> [!WARNING]
> 自动制造会操作游戏，可能带来账号限制或游戏资源损失。第一次请先同步四站并核对结果。**补料预算默认不限额**，只想用现有材料时，开启「限制每站补料预算」并将各站填为 0。

## ✨ 功能一览

| 打开这里 | 可以做什么 |
| --- | --- |
| 首页 | 启动实时识别、查看今日样本与虚拟屏兼容提示。右上角检查更新，下滑打开赛季战绩和图鉴。 |
| 统计 | 按地图、难度、容器和时间筛选。对照「仅确认」与「含待核」，查看每件物品最近 50 条记录、交易行报价、来源和时间。 |
| 对局 | 核对撤离前背包、导入行动收获截图，修正误识别，勾选或全选删除待核。 |
| 制造 | 同步技术中心、工作台、制药台和防具台。按收益榜选配方，配置队列、补料上限和运行计划，查看任务记录。 |
| 设置 | 管理运行权限、调整识别区域、备份数据、查看指南和切换测试通道。 |

## 下载安装

**[下载 Android 安装包 · v1.2.0](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.0/DeltaLoot-Mobile-v1.2.0.apk)**　·　[配套源码与构建资源](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.0/DeltaLoot-Mobile-v1.2.0-source.zip)　·　[SHA-256 文件](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.0/SHA256SUMS-v1.2.0.txt)

APK 校验值　`0946b981815c9e16591409f034afedbb700b4b2aa019af09961217f72b7054a8`

手机安装请选 Assets 中的 `DeltaLoot-Mobile-v1.2.0.apk`。自行构建请用 `DeltaLoot-Mobile-v1.2.0-source.zip`，GitHub 自动生成的 Source code 压缩包只含仓库文档。

| 想使用的功能 | 设备与授权 |
| --- | --- |
| 开箱识别、统计、战绩与图鉴 | Android 9 及以上的 ARM64 手机。实时识别时按系统提示授权屏幕共享 |
| 自动制造与虚拟屏 | Android 11 及以上的 ARM64 手机，已安装国服《三角洲行动》手游。Shizuku 和 Root 任选一种 |
| 交易行报价、制造收益榜、检查更新 | 联网获取数据 |

## 第一次使用

1. **首次启动**　阅读「使用前说明」满 5 秒后，勾选同意并继续。可在「使用指南」中勾选「以后不再弹出」。
2. **记录开箱**　首页点「开始实时识别」，按系统提示共享游戏画面。搜完一个容器后，去「对局」核对，去「统计」查看每箱出现率和物品报价。仅做开箱记录无需 Root 或 Shizuku。
3. **自动收菜**　先结束实时识别。在「制造」选择 Shizuku 或 Root，连接游戏，进入「特勤处 → 制造总览」。点「同步四站状态」，核对产物与倒计时。选择配方、队列和补料预算后，先用「仅执行一次」运行一轮，确认结果再开启循环。
4. **回看战绩**　从「对局」导入行动收获截图核对带出物资。赛季战绩与图鉴在首页下方，权限和备份集中在底栏「设置」。

[完整使用指南与常见问题](docs/USAGE.md) · [权限与数据说明](docs/PRIVACY.md)

## 怎样读统计结果

每箱出现率 = 同一筛选下出现该物品或品质的箱数 ÷ 有效样本箱数。同一箱有两件同类物品，出现箱数加 1，物品件数加 2。比如 20 个有效箱子中有 4 个出现某物品，共获得 6 件，该物品的每箱出现率为 20%，件数为 6。样本结果会随玩家的路线、筛选条件及样本量变化。

交易行单价按物品 ID 匹配 [Moligod 交易行](https://moligod.com/trade-house/)。超过 24 小时会标为历史报价，缺价时不使用本地参考价。每箱估值只计入有近期报价的已确认物品。收益榜采用[制造行情](https://moligod.com/crafting/)的预计净利和生产时间，实际成交价可能变化。

## 代码如何实现

- **开箱识别**　`Capture.java` 通过系统屏幕共享取得画面。`Tracker.java` 跟踪同一次开箱的多帧结果。遇到漏识别且能确定物品来源时，它会比较前后两次背包记录，扣掉本次已经识别的数量，把剩余的新增物品列为待核候选。
- **自动制造**　`CollectTask.java` 识别站点状态并检查操作反馈。确认出现制造倒计时后，`Production.java` 更新开工次数，只有当前队首仍与本次计划一致时才推进队列。这样可以避免点过制造按钮却没有开工时提前扣减次数。
- **行情匹配**　`StationMarket.java` 按游戏物品 ID 匹配交易行单价和更新时间。`ProfitPlan.java` 则按制造站和等级筛选配方，用预计净利除以制造小时数，供收益榜和最高时薪策略共用。

[查看取帧、图标匹配、去重、背包差分、SQLite 统计及构建步骤](docs/IMPLEMENTATION.md)

## 版本沿革

### [v1.2.0 · 自动收菜、队列续产与交易行行情](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.0)

| 开发阶段 | 当时解决的问题与改动 |
| --- | --- |
| 2.1 Beta 1 | 新增四站手动计划、倒计时、队列、预算和完工提醒，引入 GitHub 版本检查。 |
| 2.1 Beta 2 | 从提醒扩展到自动执行。接入 Shizuku 与虚拟屏，支持四站同步、领取和按队列续产。接入 Moligod 制造行情，加入首次使用说明，底栏增加制造和设置。 |
| 2.1 Beta 3 | 按爆率手账的操作顺序重排首页和制造入口，把检查更新移到首页右上角，减少在不同页面之间切换。 |
| 2.1 Beta 4 | 使用前说明增加 5 秒阅读时间，指南可选择不再弹出。首页加入图标和虚拟屏兼容提示，设置集中展示权限。四站、计划、队列和收益榜直接放进制造页，手动计划折叠。 |
| 2.1 Beta 5 | 增加 Root 授权选项。统计明细显示交易行报价、来源和时间，缺价时留空提示。预览增加退出全屏和声音控制。首页显示版本号，设置加入测试性版本体验。 |
| 2.1 Beta 6 | 未安装 Shizuku 时提供官方安装包离线安装与官网下载入口，简化首次配置。 |
| v1.2.7 本地候选包 | 试用三段数字版本号，验证正式与测试更新通道。此编号未作为独立 GitHub 发行版发布。 |
| v1.2.0 正式版 | 合并上述改动，使用正式版编号与 Android 构建号 31，可从旧构建直接覆盖升级。 |

### [v1.1.0 · 实时开箱、待核与撤离核算](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.1.0)

| 开发阶段 | 当时解决的问题与改动 |
| --- | --- |
| 1.0 初版 | 在手机上手动记下容器和物品，查看本地统计与图鉴，把样本导出分析。 |
| 2.0 Beta 1 | 为减少局内手记，接入系统屏幕共享、前台采集服务、悬浮控制与本地文字识别。加入赛季面板截图导入。 |
| 2.0 Beta 2 | 用普通零号大坝实机录屏调整横屏定位，读取左上角地图和难度，增加录屏回放验证。导入截图改为优先打开相册。 |
| 2.0 Beta 3 | 过滤未搜完、中断和疑似重复的开箱。缺少标题时参考开箱前的交互名。对比背包前后变化生成待核候选，改进弹药读数，增加两种统计口径、最近 50 条记录回查、结算截图核算和集中设置。 |
| 2.0 Beta 4 | 待核列表支持勾选、按当前筛选全选和批量删除，处理后留在列表。设置页补充版本和作者信息。 |
| v1.1.0 正式版 | 将原 `v2.0.0-beta4` 归入正式版序列。保留上述功能，统一安装包、应用内版本与正式版标识，Android 构建号从 23 升至 24。 |

正式版使用 `vX.Y.0`，测试版使用末位大于 0 的 `vX.Y.Z`，并在 GitHub 标记为 Pre-release。表格中的旧 Beta 名称记录开发过程，公开安装包以文中的两个正式版链接为准。

## 升级和反馈

请先在「设置」点「备份为 JSON」，再覆盖安装。备份包含开箱记录、战绩快照和带出物资，不含待核局部图。升级后请核对制造计划、队列和授权状态。

**用过 2.x 测试包或本地 v1.2.7 的用户请直接下载 v1.2.0。** 旧版检查更新可能按显示编号判断，因而漏报。新版 Android 构建号为 31，高于本地 v1.2.7 的 30，可直接覆盖同签名旧包。无需先装 v1.1.0。

首页右上角的「检查更新」旁显示当前版本。默认只检查正式版。打开「设置 → 帮助与关于 → 测试性版本体验」后，也会提示可用的测试版。

首页的虚拟屏提示会结合 Android 版本和实际连接模式显示。绿色表示系统支持申请独立显示和输入焦点，黄色表示主屏操作可能干扰游戏，红色表示当前使用兼容模式。第一次运行请保持亮屏解锁，观察一轮。遇到卡住或黑屏，先打开预览检查登录与弹窗，再查看「任务记录」。

开箱识别在本机处理。游戏界面变化、遮挡和网络延迟可能影响识别及自动操作，补料和续产会消耗游戏资源。长时间循环、Root 授权及不同机型上的首次离线安装仍需更多实机反馈。

反馈时请写明机型、系统版本、应用版本和复现步骤。制造问题请补充授权方式、虚拟屏提示和对应时段的运行日志，截图请遮住 UID 等个人信息。[提交问题](https://github.com/Qiuye945y/DeltaLoot-Mobile/issues)

## 💙 作者与致谢

**秋叶里的叶子（Qiuye945y）** 负责安卓端二次创作、移植与维护，开发由 **GPT-6.2 Sol** 辅助完成。把每局搜到的物品记录下来、算清容器爆率，再把反复上线收菜的操作交给队列，是这次移动端整合的出发点。[移动端项目](https://github.com/Qiuye945y/DeltaLoot-Mobile)

- **特别感谢 B 站「小仓鼠的vibe工具」** 创作原版 DeltaLoot。按容器积累个人开箱样本、按品质与物品计算出现率的思路源自原作。移动端沿用了原版 0.4.4 的物品资料和识别模板，并针对手机横屏、背包和结算画面调整了识别流程。[原作者视频](https://www.bilibili.com/video/BV1tYJh6SEgo/)
- **特别感谢 iras1 与「特勤处助手」的贡献者** 开放制造模块的实现。爆率手账移植并改造了虚拟屏、四站识别、领取与续产、队列调度、补料预算和收益排行等核心代码，重新设计了移动端入口、操作布局与授权流程。[对应源码包](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.0/DeltaLoot-Mobile-v1.2.0-source.zip)保留[上游提交](https://github.com/iras1/DeltaForceAssistant-Android/tree/b578e427925809d4b7609756437c2d66673fa88a)信息、GNU AGPL v3 许可证和第三方说明。[特勤处助手](https://github.com/iras1/DeltaForceAssistant-Android) · [参考版本 v1.0.2](https://github.com/iras1/DeltaForceAssistant-Android/releases/tag/v1.0.2)
- 感谢 **quensol 与 MaaDeltaForce 贡献者** 整理四站配方和制造时薪计算方法，感谢 **Moligod** 提供交易行报价、材料价格和制造收益数据。[MaaDeltaForce](https://github.com/quensol/MaaDeltaForce) · [Moligod](https://moligod.com/)
- 感谢 **RikkaApps、RikkaW 和 topjohnwu** 提供 Shizuku 管理器、Shizuku API 与 libsu，支持两种授权方式。内置的 Shizuku 13.6.0 保留官方签名，并已与官方发行 APK 核对 SHA-256。[Shizuku](https://github.com/RikkaApps/Shizuku/releases/tag/v13.6.0) · [Shizuku API](https://github.com/RikkaApps/Shizuku-API) · [libsu](https://github.com/topjohnwu/libsu)
- 感谢 **PaddleOCR、RapidOCR、MaaCommonAssets、ONNX Runtime 与 OpenCV** 的开发者和维护者，为手机端文字识别、模型推理和图像处理提供模型、资源与工具。[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) · [RapidOCR](https://github.com/RapidAI/RapidOCR) · [MaaCommonAssets](https://github.com/MaaXYZ/MaaCommonAssets) · [ONNX Runtime](https://github.com/microsoft/onnxruntime) · [OpenCV](https://github.com/opencv/opencv)
- 感谢 **MaaEnd 安卓端、MaaFwApp 和 MAA-Meow** 社区分享虚拟屏兼容、显示管理和输入处理经验。具体参考范围见源码包中的 `assets/THIRD-PARTY.md`。[MaaFwApp](https://github.com/Aliothmoon/MaaFwApp) · [MAA-Meow](https://github.com/Aliothmoon/MAA-Meow)
