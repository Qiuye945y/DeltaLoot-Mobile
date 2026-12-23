<h1 align="center">爆率手账 · DeltaLoot Mobile</h1>

<p align="center"><strong>《三角洲行动》安卓开箱统计与特勤处自动制造工具</strong></p>
<p align="center"><a href="https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.0">v1.2.0 正式版</a>　·　<a href="https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.8">v1.2.8 测试版</a>　·　<a href="docs/USAGE.md">使用指南</a>　·　<a href="docs/PRIVACY.md">权限与隐私</a>　·　<a href="CHANGELOG.md">版本沿革</a>　·　<a href="https://github.com/Qiuye945y/DeltaLoot-Mobile/issues">反馈问题</a></p>
<p align="center">《爆率手账》安卓端作者 <a href="https://github.com/Qiuye945y">秋叶里的叶子（Qiuye945y）</a> 已入驻爱发电。欢迎访问我的爱发电主页 <a href="https://ifdian.net/a/Qiuye945y">https://ifdian.net/a/Qiuye945y</a>，支持后续开发与维护。</p>

[![爆率手账 v1.2.6 测试版，开箱识别与战利品独立统计](docs/images/cover-v1.2.6.png)](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.6)

[下载 v1.2.8 测试版 APK](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.8/DeltaLoot-Mobile-v1.2.8-1220.apk) · [查看更新说明](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.8) · [v1.2.3 轻量版演示](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.3/DeltaLoot-Mobile-v1.2.3-Share-1080p60.mp4) · [1080p60 高码率原片](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.3/DeltaLoot-Mobile-v1.2.3-Promo-1080p60.mp4)

上图为 v1.2.6 历史封面，展示该版的首页和战利品统计页。点击封面查看 v1.2.6 更新说明，往期视频保留在[历代宣传片](#历代宣传片)。

今天搜了多少个保险箱，几箱出了金？工作台还有多久完工，下一轮该造什么？爆率手账把这两件事放在手机上完成。局内自动记录开箱，局后能逐条核对样本。离开对局后，可以按四站的完工时间领取产物，再按设好的队列续产。

> [!WARNING]
> 自动制造会操作游戏，可能带来账号限制或游戏资源损失。第一次请先同步四站并核对结果。**常规任务请先核对补料限额**，只想用现有材料时，开启「限制每站补料预算」并将各站填为 0。

## 自动制造在哪里运行

**只在手机本地运行，不调用云电脑。** 手账通过 Shizuku 或 Root 创建虚拟屏，启动手机上选定的游戏，识别画面并操作。游戏自身需要联网。手账另会获取行情、地图每日密码、图标和更新。配置了 Webhook 后可以推送任务状态。打开反馈页前请检查将传给 GitHub 的内容。

若发现陌生电脑登录、异常交易或点券变化，立即停止任务、关闭虚拟屏、撤销授权，核实登录设备，修改密码并联系腾讯客服。请勿向任何人提供验证码或登录二维码。详见[联网策略与账号异常处置](docs/PRIVACY.md)。

## [v1.2.6 测试版 · 开箱识别与战利品独立统计](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.6)

- **开箱和录屏**　改善仅共享游戏窗口时的画面定位。录屏分析在开箱时加密取帧，快速关箱时回查最后一小段。增加电脑破译奖励识别，核对弹药型号和堆叠数量。
- **战利品**　「统计」新增「普通容器」和「战利品」两个入口。战利品用自己的样本计算出现率，不计入普通容器的箱数、件数和爆率。
- **自动制造**　修复技术中心配方标题左端被裁切的问题。现在先定位完整标题，再核对型号与操作按钮，避免把 AUG 读成 JG 后反复等待。
- **帮助与关于**　新增作者的 GitHub 和爱发电主页，保留项目仓库的 Star 入口。

## v1.2.5 测试版 · 全屏 OCR 定位与每日密码

首页新增六图每日密码，可点按复制并调整卡片位置。制造模块在本机检测全屏文字，按站名定位卡片，区分配方列表与详情，再复核按钮。工作台修正弹药批量标记导致的核对超时。新版使用前说明和指南解释首次同步、预算与数据去向。设置新增联网总开关、六项独立开关、请求事件与签名核对。

**验证范围**　构建 55 已通过六组实机画面回放，真机完整领取和续产流程待验证。首次使用请先点「同步四站状态」，确认实例、角色和补料限额。联网开关仅管理手账的六类业务请求，详见[实测边界](docs/PRIVACY.md)。

## v1.2.4 测试版更新

手机双开了《三角洲行动》时，先在「制造 → 游戏实例」选原应用或系统分身。连接后，16∶9 小窗会出现在「四站状态」上方。轻点放大，退出全屏后可继续在小窗查看进度。

- **切换实例**　先停止任务、取消定时计划并关闭虚拟屏。原应用沿用之前的配置，分身单独保存队列、补料预算和四站进度。首次使用请核对账号并同步四站。
- **避免操作错实例**　手账会核对虚拟屏和游戏所属用户。分身不可用、打开了其他实例或启动超时，会停止并给出提示。
- **兼容范围**　已在小米 15 验证系统双开。第三方多开容器和工作资料暂不支持。分身内自动领取、补料与续产仍待完整实测。

[使用指南与测试范围](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.4) · [回看上一版改枪、录屏和小组件说明](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.3)

## ✨ 功能一览

| 打开这里 | 可以做什么 |
| --- | --- |
| 首页 | 启动实时识别、查看今日样本与虚拟屏兼容提示。测试版还展示地图每日密码、四站进度和近七天开箱趋势。右上角检查更新，下滑打开赛季战绩和图鉴。 |
| 统计 | 普通容器与战利品分开统计，按地图、难度、容器和时间筛选。对照「仅确认」与「含待核」，查看每件物品最近 50 条记录、交易行报价、来源和时间。 |
| 对局 | 核对撤离前背包、导入行动收获截图，修正误识别，勾选或全选删除待核。 |
| 制造 | 同步技术中心、工作台、制药台和防具台。按收益榜选配方，配置队列、补料上限和运行计划，查看任务记录。 |
| 设置 | 管理运行权限、调整识别区域、备份数据、查看指南和切换测试通道。帮助与关于提供 GitHub 和爱发电主页入口。 |

## 下载安装

| 通道 | 下载与校验 |
| --- | --- |
| [正式版 v1.2.0](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.0) | [APK](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.0/DeltaLoot-Mobile-v1.2.0.apk) · [完整源码](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.0/DeltaLoot-Mobile-v1.2.0-source.zip) · [SHA-256](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.0/SHA256SUMS-v1.2.0.txt) |
| [测试版 v1.2.8](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.8) | [APK](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.8/DeltaLoot-Mobile-v1.2.8-1220.apk) · [完整源码](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.8/DeltaLoot-Mobile-v1.2.8-1220-source.zip) · [SHA-256](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.8/SHA256SUMS-v1.2.8-1220.txt) |

手机安装请选择 APK。自行构建请下载对应版本的 安装表中的「完整源码」压缩包。GitHub 自动生成的 Source code 压缩包只含项目文档和封面。

**升级前先导出 JSON，停止任务并关闭虚拟屏。** v1.2.8 测试版构建号为 81，v1.2.0 正式版为 31。使用相同签名可从正式版覆盖升级。安装测试版后通常无法直接覆盖退回旧正式版，关闭测试通道也不会降级。请勿为降级直接卸载，以免丢失本机记录。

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

v1.2.6 起，先选择「普通容器」或「战利品」。例如搜了 10 个普通容器和 2 个战利品包，普通容器出金 2 箱，战利品出金 1 包，两个出金率分别为 20% 和 50%。滑动战利品列表可能漏掉不可见物品。

每箱出现率 = 同一筛选下出现该物品或品质的箱数 ÷ 有效样本箱数。同一箱有两件同类物品，出现箱数加 1，物品件数加 2。比如 20 个有效箱子中有 4 个出现某物品，共获得 6 件，该物品的每箱出现率为 20%，件数为 6。样本结果会随玩家的路线、筛选条件及样本量变化。

交易行单价按物品 ID 匹配 [Moligod 交易行](https://moligod.com/trade-house/)。超过 24 小时会标为历史报价，缺价时不使用本地参考价。每箱估值只计入有近期报价的已确认物品。收益榜采用[制造行情](https://moligod.com/crafting/)的预计净利和生产时间，实际成交价可能变化。

## 代码如何实现

- **识别游戏实例**　`GameSpace.java` 通过系统用户与序列号识别分身，`ScreenService.java` 确认虚拟屏焦点，`StationStores.java` 分开保存制造数据。
- **识别配方页**　`ManufacturePage.java` 对标题做多范围识别，再核对完整型号。识别到返回图形、站点标题和配方特征后，`CollectTask.java` 等待连续画面确认才返回总览。
- **避开挖孔和导航栏**　`SafeArea.java` 根据系统提供的窗口边界计算可用空间。`PreviewBounds.java` 为工具栏和游戏画面分配独立区域，游戏触控按实际预览宽高换算。

- **开箱识别**　`Capture.java` 通过系统屏幕共享取得画面。`Tracker.java` 跟踪同一次开箱的多帧结果。遇到漏识别且能确定物品来源时，它会比较前后两次背包记录，扣掉本次已经识别的数量，把剩余的新增物品列为待核候选。
- **自动制造**　`CollectTask.java` 识别站点状态并检查操作反馈。确认出现制造倒计时后，`Production.java` 更新开工次数，只有当前队首仍与本次计划一致时才推进队列。这样可以避免点过制造按钮却没有开工时提前扣减次数。
- **行情匹配**　`StationMarket.java` 按游戏物品 ID 匹配交易行单价和更新时间。`ProfitPlan.java` 则按制造站和等级筛选配方，用预计净利除以制造小时数，供收益榜和最高时薪策略共用。

[查看取帧、图标匹配、去重、背包差分、SQLite 统计及构建步骤](docs/IMPLEMENTATION.md)

## 历代宣传片

| 版本 | 宣传片 | 原图 |
| --- | --- | --- |
| [v1.2.3 测试版](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.3) | [改枪方案、录屏分析与四站进度](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.3/DeltaLoot-Mobile-v1.2.3-Promo-1080p60.mp4) | [高清封面](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.3/DeltaLoot-Mobile-v1.2.3-Cover.png) |
| [v1.2.2 测试版](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.2) | [新版首页、开箱识别与四站制造 · 60 秒](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.2/DeltaLoot-Mobile-v1.2.2-Promo-1080p60.mp4) | [新版封面](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.2/DeltaLoot-Mobile-v1.2.2-Cover.png) |
| [v1.2.0 正式版](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.0) | [开箱记录、物品回查与制造收益榜 · 60 秒](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.0/DeltaLoot-Mobile-v1.2.0-Promo-1080p60.mp4) | [原版封面](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.0/DeltaLoot-Mobile-v1.2.0-Cover.png) |

## 版本沿革

### [v1.2.6 测试版 · 开箱识别与战利品独立统计](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.6)

构建 59 整合录屏关箱回查、普通容器和战利品分开统计、弹药数量核对、技术中心配方标题修复及作者主页入口。[使用指南](docs/USAGE.md) · [实现与验证范围](docs/IMPLEMENTATION.md)

### [v1.2.5 测试版 · 全屏 OCR 定位与每日密码](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.5)

- 构建 55 在本机识别虚拟屏文字，按四站标题计算位置，复核配方型号与按钮。
- 新增每日地图密码、六类联网开关、请求记录、安装包摘要与开屏图解。

### [v1.2.4 测试版 · 双开分身与预览修复](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.4)

- 构建 51 支持在「制造 → 游戏实例」选择原应用或系统分身，记住选择，分别保存队列、预算、任务日志和四站进度。
- 启动时核对虚拟屏焦点和系统用户，遇到选错实例、选择弹窗或超时会停止并提示。小窗重新放在连接状态下方，可进入全屏再返回。
- 小米 15 已验证双开启动及预览切换。其他厂商的分身、Root 路径和分身内实际领取、补料、续产仍待实测。

### [v1.2.3 测试版 · 改枪方案、录屏分析与桌面进度](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.3)

- 构建 49 新增 11 套改枪方案、收藏和自定义分享码，支持导入本地录屏、预览后补记开箱，并按同条件等量样本对比爆率。
- 增加单站执行、智能托管、全站补料预算和产出日志。新增三种尺寸的桌面小组件、实时进度通知和小米超级岛短标题。
- 新增主题强调色、首页排序和 GitHub 反馈填写页。养号手册的作者笔记和社区观点仅供交流。

### [v1.2.2 测试版 · 由配方详情返回总览、弹药识别与全屏侧栏](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/tag/v1.2.2)

**包含 v1.2.1 本地迭代。** 制造页与其他底栏页面共用窗口，加入跟随系统、浅色和深色主题。虚拟屏支持单独控制游戏声音，设置底部可前往 GitHub 仓库。v1.2.1 未单独公开发行。

[本次验证记录与版本对照](CHANGELOG.md)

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

正式版使用 `vX.Y.0`，测试版使用末位大于 0 的 `vX.Y.Z`，并在 GitHub 标记为 Pre-release。表格中的旧 Beta 名称记录开发过程，各版安装包和配套源码见[发行列表](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases)。

## 升级和反馈

在「设置」选择「备份为 JSON」。备份包含开箱记录、战绩快照和带出物资，不含待核局部图。升级后请核对制造计划、队列和授权状态。

旧版 2.x 测试包或本地 v1.2.7 可能因编号变化漏报更新，请从上方下载表选择通道并手动升级。

首页右上角的「检查更新」旁显示当前版本。默认只检查正式版。打开「设置 → 帮助与关于 → 测试性版本体验」后，也会提示可用的测试版。

首页的虚拟屏提示会结合 Android 版本和实际连接模式显示。绿色表示系统支持申请独立显示和输入焦点，黄色表示主屏操作可能干扰游戏，红色表示当前使用兼容模式。第一次运行请保持亮屏解锁，观察一轮。遇到卡住或黑屏，先打开预览检查登录与弹窗，再查看「任务记录」。

开箱识别在本机处理。游戏界面变化、遮挡和网络延迟可能影响识别及自动操作，补料和续产会消耗游戏资源。长时间循环、Root 授权及不同机型上的首次离线安装仍需更多实机反馈。

反馈时请写明机型、系统版本、应用版本和复现步骤。制造问题请补充授权方式、虚拟屏提示和对应时段的运行日志，截图请遮住 UID 等个人信息。[提交问题](https://github.com/Qiuye945y/DeltaLoot-Mobile/issues)

## 💙 作者与致谢

**秋叶里的叶子** · [Qiuye945y](https://github.com/Qiuye945y) · [爱发电主页](https://ifdian.net/a/Qiuye945y)

负责安卓端二次创作、移植与维护，开发由 **GPT-6.2 Sol** 辅助完成。把每局搜到的物品记录下来、算清容器爆率，再把反复上线收菜的操作交给队列，是这次移动端整合的出发点。[移动端项目](https://github.com/Qiuye945y/DeltaLoot-Mobile)

- **特别感谢 B 站「小仓鼠的vibe工具」** 创作原版 DeltaLoot。按容器积累个人开箱样本、按品质与物品计算出现率的思路源自原作。移动端沿用了原版 0.4.4 的物品资料和识别模板，并针对手机横屏、背包和结算画面调整了识别流程。[原作者视频](https://www.bilibili.com/video/BV1tYJh6SEgo/)
- **特别感谢 iras1 与「特勤处助手」的贡献者** 开放制造模块的实现。爆率手账移植并改造了虚拟屏、四站识别、领取与续产、队列调度、补料预算和收益排行等核心代码，重新设计了移动端入口、操作布局与授权流程。[v1.2.5 配套源码](https://github.com/Qiuye945y/DeltaLoot-Mobile/releases/download/v1.2.5/DeltaLoot-Mobile-v1.2.5-source.zip)保留[上游提交](https://github.com/iras1/DeltaForceAssistant-Android/tree/b578e427925809d4b7609756437c2d66673fa88a)信息、GNU AGPL v3 许可证和第三方说明。[特勤处助手](https://github.com/iras1/DeltaForceAssistant-Android) · [参考版本 v1.0.2](https://github.com/iras1/DeltaForceAssistant-Android/releases/tag/v1.0.2)
- 感谢 **quensol 与 MaaDeltaForce 贡献者** 整理四站配方和制造时薪计算方法，感谢 **Moligod** 提供交易行报价、材料价格和制造收益数据。[MaaDeltaForce](https://github.com/quensol/MaaDeltaForce) · [Moligod](https://moligod.com/)
- 感谢 **RikkaApps、RikkaW 和 topjohnwu** 提供 Shizuku 管理器、Shizuku API 与 libsu，支持两种授权方式。内置的 Shizuku 13.6.0 保留官方签名，并已与官方发行 APK 核对 SHA-256。[Shizuku](https://github.com/RikkaApps/Shizuku/releases/tag/v13.6.0) · [Shizuku API](https://github.com/RikkaApps/Shizuku-API) · [libsu](https://github.com/topjohnwu/libsu)
- 感谢 **PaddleOCR、RapidOCR、MaaCommonAssets、ONNX Runtime 与 OpenCV** 的开发者和维护者，为手机端文字识别、模型推理和图像处理提供模型、资源与工具。[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) · [RapidOCR](https://github.com/RapidAI/RapidOCR) · [MaaCommonAssets](https://github.com/MaaXYZ/MaaCommonAssets) · [ONNX Runtime](https://github.com/microsoft/onnxruntime) · [OpenCV](https://github.com/opencv/opencv)
- 感谢 **MaaEnd 安卓端、MaaFwApp 和 MAA-Meow** 社区分享虚拟屏兼容、显示管理和输入处理经验。具体参考范围见源码包中的 `assets/THIRD-PARTY.md`。[MaaFwApp](https://github.com/Aliothmoon/MaaFwApp) · [MAA-Meow](https://github.com/Aliothmoon/MAA-Meow)
