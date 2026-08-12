[首页](https://github.com/RuolunWeng/SHCdyna/wiki) · **简体中文** · [English](https://github.com/RuolunWeng/SHCdyna/wiki/User-Guide-en-US) · [Français](https://github.com/RuolunWeng/SHCdyna/wiki/User-Guide-fr-FR)

# SHCdyna 1.1.0 用户说明书

SHCdyna 把 Faust 音频程序变成可以触摸、倾斜、摇动、接收麦克风和播放
声音文件的移动乐器。本说明面向普通用户、教师、学生和现场演奏者。

## 1. 先理解三个平台

| 平台 | 主要用途 | 运行方式 |
| --- | --- | --- |
| Desktop Companion | 创建、浏览、打包、发送 Piece；为 Android 构建可信 AOT | Windows/macOS |
| Android | 导入、演奏、读取传感器；可运行已验证 AOT | Interpreter 默认，AOT 可选 |
| iOS | 接收 Piece 或 Collection 并演奏 | libfaust Interpreter |

Android 和 iOS 共用 `.FaustPiece` 与 `.FaustPieceCollection` 文件格式。
Teaching Collection 是预置模板，不是另一种文件格式。Desktop 的自定义
Collection 可以从任意多个有效 Piece 建立。

## 2. 安装

### Windows Desktop

1. 运行 `SHCdyna-Faust-Desktop-Setup-x64.exe`，按当前用户安装即可。
2. 启动 **SHCdyna Faust Desktop**，进入 **Setup**。
3. 点击 **Check Again**。Windows 包含 Android platform-tools 和 WebView2
   引导程序；若缺少 Faust、Wasmtime、Bash、jq 或压缩工具，点击
   **Open Guided Installer**，完成后重启 Desktop 再检查。
4. 只有看到 **App ready** 才能创作和浏览；发送到 Android 需要
   **Android ready**；构建 AOT 需要 **AOT ready**。

### macOS Desktop

打开发布的 DMG，把 App 拖入 Applications，启动后在 **Setup** 检查依赖。
如需 Android 或 AOT 工具，使用 **Open Guided Installer**，完成后重新打开
Desktop。iOS 的 AirDrop 分享功能在 macOS 上由系统提供。

### Android

安装 `SHCdyna-Android-release.apk`，首次启动时允许麦克风权限。若要从
Desktop 发送：打开开发者选项和 USB 调试，用 USB 连接电脑，并接受手机上的
授权提示。

### iOS

从受信任的 App Store 来源安装 SHCdyna。iOS 不需要 Desktop 才能播放已经
收到的 `.FaustPiece`，但 Desktop 能帮助你整理和发送文件。

## 3. 第一次运行：一条完整路径

```mermaid
flowchart LR
  A[创建或选择 FaustPiece] --> B[Desktop Browse]
  B --> C[Send to Android / Share to iOS]
  C --> D[手机导入并先用 Interpreter 播放]
  D --> E{Android 需要 AOT?}
  E -- 否 --> F[继续使用 Interpreter]
  E -- 是 --> G[Desktop Deploy: Refresh Requests]
  G --> H[勾选同一个 Piece]
  H --> I[Build + Deploy]
  I --> J[Android 显示 AOT]
```

务必先确认手机实际打开的是目标 Piece。AOT 请求、源文件和设备上的
Piece 必须属于同一个名称和内容；源文件改过以后，旧 AOT 会自动被视为
过期，不能继续运行。

## 4. 单个 Piece 的使用

在 Desktop 的 **Browse Sources** 选择 `.FaustPiece`，选中后它成为
**Current Piece**。选择 **Send to Android**，或使用 **Share to iOS...**。
手机导入后，Piece 会作为普通用户 Piece 出现在 Piece 列表中，可以单独
打开、保存控制参数和删除。导入并不会自动打开所有 Piece，也不会自动
开启 AOT。

### Interpreter 与 AOT

- **Interpreter**：立即运行，适合第一次检查声音、UI、麦克风和 motion。
- **AOT**：Desktop 针对已验证的 Piece 生成并部署 Android AOT；只在手机
  标题显示 `[AOT]` 且状态为 verified 时认为成功。
- 验证失败、启动失败或音频健康检查失败时，Android 应回到匹配的
  Interpreter。回退是保护机制，不是可以绕过验证的提示。

**AOT 全称是 Ahead-Of-Time compilation，即预先编译。**简单说，Interpreter
是在手机打开 Faust 源码时直接解释运行；AOT 则要在演奏前先把源码编译成适合
目标 Android 设备的可执行模块。

Android 收到的 `.FaustPiece` 是源码包，不是现成的 AOT。手机可以马上用
Interpreter 播放它，但当前 Android Wasmtime 运行时只负责加载预编译 `.cwasm`，
并不包含完整的任意 Faust/Wasm/AOT 编译工具链。把整套工具放进 APK 会增加体积、
依赖和兼容风险；而且 AOT 必须准确匹配 Piece 源码、资源、CPU 架构和 Wasmtime
版本，不能在 Piece 修改后误用旧产物。

因此 AOT 要经过下面的流程：

```text
手机收到 Piece -> Interpreter 立即运行
-> 手机生成当前 Piece 和设备的 Request
-> Desktop 用完整工具链编译
-> Desktop 返回带 manifest、来源和 SHA-256 的 AOT
-> 手机验证完全匹配后运行
```

Request 的作用是把“一台设备、一个 Piece、一个源码版本”绑定在一起。源码或
资源变化后，旧 AOT 会显示为 stale，需要重新 Request、Build + Deploy。任何
目标、摘要、能力、启动或音频健康检查失败，Android 都拒绝该 AOT，并安全回到
Interpreter。流程看起来比直接发送复杂，但它保证了构建目标正确、版本一一对应，
并防止手机运行错误或被替换的可执行内容。iOS 当前只使用 Interpreter。

## 5. Collection：建立、发送、更新和删除

### 建立 Collection

进入 Desktop **Browse Sources**：

1. 选择 **Teaching Collections**，可建立 80、T30、C30 或 P20 预置包；或
   在自定义 Collection 中勾选任意 Piece。
2. 设置名称，可选填稳定的 Collection ID。
3. 点击打包并等待校验完成。
4. 使用刚生成的那个 `.FaustPieceCollection` 发送，不要在 Deploy 页面
   重新拼装第二个包。

### 发送到 Android / iOS

Desktop 发送的是一个经过完整校验的精确文件。Android 导入时会逐 Piece
显示新增、无变化、更新和冲突，并在写入前让用户勾选。iOS 使用同一个
Collection 文件，通过 AirDrop、Files、iCloud Drive 或 Finder 传输；iOS
继续使用 Interpreter，不执行 Android AOT。

### 更新 Collection

先记住：**Collection 是一个打包文件和一组管理记录，不是手机里的文件夹**。
导入后，手机仍然把每个 `.FaustPiece` 当成一个可以单独打开的普通 Piece。
Collection 只负责说明“这些 Piece 原来属于同一个包”，不会把它们锁在一起。

**更新包是在 Browse Sources 完成的，不是在 Deploy 完成的。** 两个页面的
职责不同：

| 页面 | 负责什么 | 不负责什么 |
| --- | --- | --- |
| **Browse Sources** | 选择 Piece、填写 Collection ID、重新打包、发送新包 | 不直接构建 Android AOT |
| **Deploy > Imported Collection AOT** | 使用 Browse 已发送的那个精确包，生成请求、构建和部署 AOT | 不编辑成员、不重新打包、不替换手机里的 Piece |

因此，想更新 Collection 时先回到 **Browse Sources**，重新勾选需要发布的
Piece 并填入原来的 `collectionId`，打包后再次 **Send Collection to Android**。
手机完成导入确认后，才回到 **Deploy** 做 AOT 请求和部署。

要发布更新，请按下面做：

1. 在 Desktop 中修改需要修改的 Piece，然后用**原来的 `collectionId`**重新
   建立 Collection。相同 ID 表示“这是同一个 Collection 的新版本”；系统会
   产生新的 revision。
2. 把这个新生成的 `.FaustPieceCollection` 发送到手机。不要在手机上手动
   替换同名文件，也不要在 Deploy 页面重新打包。
3. Android 会逐项显示结果：**新增、未变化、可更新、冲突**。新增和系统能
   证明是原 Collection 所有的更新会默认勾选；你可以取消某一项的勾选。
4. 点击确认后，只有勾选的项目会改变。未勾选的项目保持原样；新包里没有
   的旧成员也会保留，不会因为“更新 Collection”而自动删除。

更新后的实际结果：

| 情况 | 手机里的 Piece | 原来的 AOT |
| --- | --- | --- |
| Piece 内容没有变 | 保留 | 继续有效 |
| Piece 内容被确认更新 | 替换为新版本 | 标记过期，需重新 Build + Deploy |
| 新增 Piece | 加入手机 | 尚无 AOT，需单独建立 |
| 冲突或未勾选 | 保留旧版本 | 保留现状，不会被静默覆盖 |

所以，**更新 Collection 不等于自动更新全部 AOT**。它先更新手机里的
Interpreter Piece；需要 AOT 的项目还要在 Desktop Deploy 中明确勾选并重新
构建。旧的过期 AOT 不会被拿来运行，也不会影响其他 Piece。

### 删除的含义

删除时先问自己：**我要删电脑上的包、手机里的 Piece，还是只删 AOT？**
这三件事不是同一件事：

| 你要做的事 | 操作结果 | 不会发生什么 |
| --- | --- | --- |
| 删除/移动 Desktop 上的 `.FaustPieceCollection` 文件 | 只影响电脑上的传输包；以后不能从这个文件发送或更新 | 不会删除手机里已经导入的 Piece |
| **Android Delete AOT** | 删除选中 Piece 的 AOT 部署，让它回到 Interpreter | 不删除 Piece、控制参数或其他 Piece 的 AOT |
| **Android Delete Pieces** | 删除明确勾选的手机 Piece，以及它对应的 AOT/部署记录 | 不删除 Desktop 源文件或其他未勾选 Piece |

当前版本没有“删除整个 Collection 后自动清空手机全部成员”的快捷操作，
这是故意的：Collection 里的 Piece 可能已经被单独使用，也可能被其他
Collection 引用。

如果一个 Piece 被多个 Collection 引用，要区分两种要求：

- **从当前 Collection 的新版本中移除它**：可以。重新打包时不选它，导入
  新 revision 后，它应从这个 Collection 的成员关系中脱离，但手机仍保留
  这个 Piece，因为其他 Collection 还在引用它。
- **从手机物理删除这个 Piece**：只有确认没有其他 Collection 引用时才应做。
  当前 Desktop 的 **Android Delete Pieces** 是按选中的 Piece 名称执行物理
  删除，不是“只解除当前 Collection 关联”的按钮；共享 Piece 不应使用这个
  操作。若界面报告它被其他 Collection 使用，应保留 Piece，不能强删。

需要清理 AOT 时，可单独选择 **Android Delete AOT**；这不会删除 Piece。
需要清理 Piece 时，请在 Desktop 的 Collection 行/请求行中明确勾选目标，先
确认它没有共享引用，再选择 **Android Delete Pieces**。

删除规则：

- 空选择永远不是“全部”，系统会拒绝；
- 正在运行、被本地修改、来源不明或被其他 Collection 使用的 Piece 可能被
  排除并报告，不会静默强删；
- 先删 AOT 只会让 Piece 回到 Interpreter；先删 Piece 才会连同该 Piece 的
  AOT/部署记录一起清理；
- 删除 Desktop 包文件不会撤销手机上的导入。

## 6. 80 个 Teaching Pieces 教程

学习顺序是 **T 基础 -> C 组合 -> P 综合演奏**：

| 组别 | 编号 | 学习内容 |
| --- | --- | --- |
| Fundamentals | T01-T05 | 振荡器、频谱、噪声、调制、削波 |
| Touch | T06-T10 | 按钮、滑块、XY Pad、多点触摸 |
| Motion | T11-T15 | 倾斜、加速度、陀螺仪、手势平滑 |
| Microphone | T16-T20 | 滤波、环形调制、延迟、动态、冻结 |
| Rhythm/Form | T21-T25 | 脉冲、计数、采样保持、Cue、场景 |
| Synthesis/Space | T26-T30 | 减法、FM、模态、弦、混响 |
| Combined | C01-C30 | 把多个控制模块组成可演奏乐器 |
| Composite | P01-P20 | 麦克风、振荡器、噪声、Cue、soundfile 综合 |

### 6.1 T01：最小可演奏乐器

```faust
freq = hslider("Frequency [unit:Hz] [SHCUI: Tone hslider 0 0 72 24 40 170 255 220]",
               440, 80, 1600, 1) : si.smoo;
amp = vslider("Amplitude [SHCUI: Tone vslider 72 0 28 72 40 255 150 220]",
              0.2, 0, 0.5, 0.001) : si.smoo;
gate = checkbox("Play [SHCUI: Tone checkbox 0 24 72 48 40 220 90 220]") : si.smoo;
process = os.osc(freq) * amp * gate <: _,_;
```

`os.osc(freq)` 产生正弦波，`amp` 控制音量，`gate` 决定是否发声。
`si.smoo` 避免手指移动造成点击声。`SHCUI` 中的坐标是百分比；因此这个
例子会生成一个频率滑块、音量滑块和播放按钮。先用 T01 验证音频，再进入
后面的 motion 例子。

### 6.2 T06：XY Pad 如何同时控制两个参数

```faust
pad  = checkbox("FilterPad [SHCUI: Touch pad 0 0 100 82 40 170 255 210]") : si.smoo;
padX = hslider("FilterPad_X [hidden:1]", 0.45, 0, 1, 0.001) : si.smoo;
padY = hslider("FilterPad_Y [hidden:1]", 0.35, 0, 1, 0.001) : si.smoo;
cutoff = 120 + 8000*padX*padX;
q = 1 + 18*padY;
process = no.noise : fi.resonlp(cutoff,q,1) : *(pad*0.2) <: _,_;
```

Pad 的 X 值映射截止频率，Y 值映射共振，触摸状态负责开关声音。`_X` 和
`_Y` 是隐藏控制叶子，由 SHCdyna Pad 写入；它们不是两个额外的可见滑块。

### 6.3 T11：motion 只负责控制，不自动发声

```faust
tilt = hslider("Tilt [motion:ixp] [hidden:1]", 0.3, 0, 1, 0.001) : si.smoo;
gate = checkbox("Play [SHCUI: Tilt checkbox 0 0 100 62 60 220 100 220]") : si.smoo;
freq = 110*pow(2,4*tilt);
process = os.triangle(freq) * gate * level <: _,_;
```

`[motion:ixp]` 把倾斜描述符写入 `tilt`。它改变音高，但 `gate` 仍然必须
打开才有声音。没有传感器或没有授权时，参数不会神奇地变成手指控制；要
测试无传感器行为，请用带有可见滑块的例子或先启用传感器权限。

### 6.4 T16、T25、T27、C01、P01：逐层组合

- **T16**：麦克风是输入，`active` 和 `wet` 决定旁路/湿声比例，倾斜改变
  低通截止频率；先授权麦克风，再打开 Effect。
- **T25**：`cue` 选择 Silence、Drone、Wind、Pulse；Next、Previous、Reset
  是控制 Cue 状态的按钮，适合学习“一个乐器包含多个场景”。
- **T27**：`freq` 是载波，`ratio` 是调制器与载波的频率比，`index` 是调制
  深度；依次只改一个参数，能听出 FM 频谱如何扩展。
- **C01**：触摸 Pad 选择音符，倾斜弯曲音高，摇动打开 FM 频谱。这是 T06、
  T11、T12/T27 的组合，适合用来检查多输入是否都真实生效。
- **P01**：soundfile 循环作为声源，倾斜控制播放速度，陀螺仪控制滤波，
  复选框控制循环开关。没有音频文件或权限时应先修复资源问题，不要用
  AOT 来掩盖输入缺失。

### 6.5 motion 检查法

每个 motion Piece 都按这个顺序检查：确认权限 -> 静止观察基线 -> 单轴缓慢
移动 -> 回到中位 -> 快速动作 -> 关闭传感器/改用 Interpreter 对照。若代码中
参数是 `[hidden:1]`，它预期来自 motion，不是可触摸滑块。若想让用户无传感器
时也能控制，必须在 Faust 代码中提供独立的可见 SHCUI 控件。

## 7. 常见问题处理

| 现象 | 处理 |
| --- | --- |
| Desktop 空白 | 重新打开应用；检查 WebView2；进入 Setup 查看 App ready |
| 找不到 Android | 打开 USB 调试、接受授权，换线后 Refresh Devices |
| Send 失败 | 确认手机安装 SHCdyna、选择正确设备和有效文件 |
| Collection 冲突 | 不要强制覆盖；检查本地 Piece 是否被修改，逐项选择 |
| AOT 按钮不可用 | 检查 AOT ready、请求是否属于当前 Piece、是否 stale |
| AOT 有杂音 | 先切回 Interpreter 对照；检查采样率、输入源、motion 和 soundfile |
| motion 无反应 | 检查传感器权限/系统开关，保持设备移动，并确认代码路径不是可见滑块 |
| iOS 没有 AOT | 正常；iOS 当前使用 Interpreter |
| 删除报错 | 重新选择明确的行，先刷新设备；不要把空选择当全部删除 |

保留 Desktop 的 **Last Handoff** 和手机显示的 Piece 名称。提交问题时只需
提供版本、平台、Piece 名称、Interpreter/AOT、复现步骤和错误时间；不要分享
设备序列号、签名材料或私人文件。

## 8. 文件和术语速查

- `.FaustPiece`：一个独立可运行的 Faust 乐器 ZIP。
- `.FaustPieceCollection`：多个 Piece 的确定性传输包；v1 可读，Desktop
  当前写 v2。
- Interpreter：即时 Faust/MIR 运行路径。
- AOT：Desktop 构建、验证后供 Android 运行的 Wasmtime 模块。
- Request：Android 运行后导出的 AOT 构建请求。
- stale：源、请求或部署内容不再匹配，不能继续作为有效 AOT。
- Collection revision：同一 Collection ID 的一次内容版本。
