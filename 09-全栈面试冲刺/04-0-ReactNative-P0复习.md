# React Native P0 复习

> 适用：百农社 二轮技术面（现场）
>
> 范围：架构原理、启动链路、组件与导航、列表性能、原生能力、热更新与发版
>
> 主线：以空尘 App（RN 0.87 / React 19 / 自建热更新）为项目锚点，所有结论都能落到实现上。

## 0. 这场的 RN 考法

岗位标题就是 React Native，JD 职责第一条是「负责香港会员 APP 的功能迭代、架构改动与持续优化」，同时要接美国会员 APP。技术负责人大概率会问：

- 你们 RN 版本？新架构用了吗，带来什么变化？
- 长列表 / 启动慢怎么优化？
- 原生能力怎么接？热更新怎么做、怎么回滚？
- 怎么保证发版质量？

准备方式：**空尘的架构、发版、热更新三件事必须能讲 2 分钟**，这是你和其他候选人最大的差异。

---

## 1. 架构原理

### 1.1 旧架构

**60 秒骨架**：JS 线程、原生线程、Shadow 线程三线程模型；JS 与原生通过 Bridge 异步批量传递序列化消息，UI 更新要等桥接往返。问题是通信异步、序列化开销大、高频交互（手势 / 滚动）容易掉帧。

### 1.2 新架构

| 组件 | 解决的问题 |
|------|------------|
| **JSI** | JS 通过 C++ Host Object 直接调用原生方法，可同步、无序列化 |
| **TurboModules** | 原生模块按需懒加载，启动更快；类型由 Codegen 生成 |
| **Fabric** | 新渲染器，UI 树在 C++ 层，支持并发与同步布局 |
| **Codegen** | 从 TS 类型生成 C++ / ObjC / Java 接口，编译期校验 |
| **Bridgeless** | 去掉 Bridge，直接走 JSI，RN 0.76 起默认 |

**追问**：

| 追问 | 回答 |
|------|------|
| 新架构一定更快吗 | 首屏与交互通常更好，但迁移有成本；第三方库要适配，Reanimated 4 就要求新架构 |
| Hermes 是什么 | JS 引擎，预编译字节码，启动快、内存低；不支持 JIT，但移动端够用 |
| 为什么 RN 0.87 要配 React 19 | 新架构与并发渲染能力绑定，版本要配套 |

**项目挂钩**：空尘直接锁定 RN 0.87 + React 19 + 新架构，Reanimated 4 的 worklet 跑在 UI 线程，列表滚动动画不受 JS 线程阻塞影响。

### 1.3 启动链路与优化

**链路**：原生启动 → 加载 Hermes bundle → 执行 JS → 注册组件 → 渲染首屏 → 启动图淡出 → 拉远程配置 / 检查更新。

**优化手段**：

- Hermes + 预编译 bundle，减少解析时间。
- 首屏只做必要初始化：空尘把「隐私状态、语言、关怀模式」并行读取后再放开渲染，避免首帧字号闪烁；远程配置与版本检查放到首屏可交互之后。
- 启动图在 `onLayout` / 导航 ready 后再隐藏，不用固定定时器。
- 延迟初始化非首屏模块、图片预加载、减少首屏请求。
- 原生启动屏（bootsplash）与首帧页衔接，避免白屏。

**项目挂钩**：空尘的 `App.tsx` 里用 `Promise.all` 并行读隐私、语言、关怀模式，`launchReady` 同时满足「状态读完 + 导航挂载」才淡出启动图；Android 12+ 用系统启动屏规范。

---

## 2. 组件、样式与导航

### 2.1 基础

| 主题 | 要点 |
|------|------|
| 核心组件 | `View` / `Text` / `Image` / `TextInput` / `Pressable` / `ScrollView` |
| 列表 | `FlatList`（虚拟化）/ `SectionList`；`ScrollView` 只适合少量内容 |
| 样式 | 无 CSS 选择器，Flex 默认 `column`；`StyleSheet.create`；单位是 dp |
| 适配 | `useWindowDimensions`、`SafeAreaView` / safe-area-context、`Platform.select` |
| 图片 | 固定宽高避免布局跳动；缓存策略；大图压缩 |
| 动画 | `Animated`（JS 驱动）vs Reanimated（UI 线程 worklet） |

### 2.2 导航

- React Navigation 7：Native Stack（原生栈）+ Bottom Tabs + Material Top Tabs。
- 参数传递：路由 params 只放可序列化数据，复杂数据走 store / 查询缓存。
- 深链：`Linking` 处理冷启动与运行期 URL，统一路由分发。
- Android 返回键：全局 back handler 策略，避免误退出。
- 鉴权路由：根导航按登录态切换 Auth Stack / Main Stack，避免登录后返回栈残留。

**项目挂钩**：空尘用 Native Stack + 自定义 TabBar，账号态切换时重建导航树；通知与名片深链统一走 `pushRouter`，冷启动用 `getInitialURL`，运行期监听 `url` 事件。

---

## 3. 列表性能（必问）

**问法**：FlatList 卡顿怎么优化？

**60 秒骨架**：

1. `keyExtractor` 用稳定业务 ID，不用 index。
2. `getItemLayout` 给固定高度，跳过测量。
3. 控制 `initialNumToRender`、`windowSize`、`maxToRenderPerBatch`、`removeClippedSubviews`。
4. 行组件 `React.memo`，`renderItem` 用 `useCallback`，避免每次渲染新建函数。
5. 分页加载，`onEndReachedThreshold` 合理；下拉刷新用 `RefreshControl`。
6. 图片固定尺寸、懒加载；复杂行拆分或预计算。
7. 动画交给 Reanimated，避免 JS 线程每帧 setState。

**追问**：数据量大到几万条怎么办？——分页 + 游标；必要时用 FlashList / 自研回收；不要一次 `setState` 全量。

**项目挂钩**：空尘红尘时间流有 3716 条存量数据，按天分组、按年份分段，首屏只渲染当前段，滚动分页拉取；行组件拆出封面、正文、图片九宫格，图片按需加载。

---

## 4. 原生能力

### 4.1 通信方式

| 方式 | 适用 |
|------|------|
| Native Module | 调用原生方法（相机、通讯录、定位、生物识别） |
| Native Component | 嵌入原生视图（地图、相机预览、原生播放器） |
| JSI / TurboModule | 新架构下高性能、可同步的模块 |
| 事件 | 原生向 JS 发事件（推送、播放进度、权限变化） |

**权限**：`react-native-permissions` 统一申请；被拒绝要有引导文案与跳设置；Android 13 媒体权限细分。

**项目挂钩**：空尘接了相机 / 相册（camera-kit、image-picker、camera-roll）、通讯录（contacts）、定位（geolocation）、Keychain、生物识别、推送、深链、文件选择、二维码。

### 4.2 安全与合规（空尘的差异化）

- 令牌存 Keychain，不落 AsyncStorage。
- 请求签名：参数 + 时间戳 + nonce + HMAC，服务端校验时间窗与 nonce 防重放。
- Android 隐私同意门：未同意前不初始化网络、不读设备信息。
- 应用锁：冷启动验证、回前台超时再验；支持生物识别 / 密码 / 短信验证码。
- 密钥库：两级解锁、明文按需解密、每日查看限额、审计日志。

**追问**：前端加密有意义吗？——密钥不能硬编码在包里；真正安全靠服务端鉴权 + 传输 TLS + 敏感数据最小化；本地加密主要是提高逆向成本。

---

## 5. 热更新与发版（JD 关注）

### 5.1 热更新

**原理**：只替换 JS bundle 与资源，原生代码不变；App 启动时检查版本 → 下载 → 校验签名 → 下次启动生效；失败自动回滚到内置包。

**边界**：

- 不能改原生代码、权限、SDK，否则必须整包。
- iOS 审核对「改变功能的热更新」敏感，要遵守规则，不能绕过审核。
- 必须有版本 / 渠道 / 灰度 / 回滚，否则一次坏包全量出事。

**项目挂钩**：空尘用自托管 hot-updater（Cloudflare D1 + R2 + Worker），按 dev / staging / prod 与 official / store 渠道分发；发布记录写 CHANGELOG（版本、包大小、MD5 / SHA-256、渠道、状态）；原生资源改动（如启动屏）明确不能热更，必须整包。

### 5.2 发版

| 平台 | 要点 |
|------|------|
| Android | 签名证书、`versionCode` 递增、flavor 区分环境与渠道、混淆、AAB / APK |
| iOS | 证书 / 描述文件、Bundle ID、TestFlight 灰度、审核备注 |
| 通用 | 多环境配置（dev / staging / prod）、崩溃监控、灰度放量、回滚预案 |

**项目挂钩**：空尘 Android 用 `env` × `dist` 双维度 flavor，`applicationId` 按环境加 `.dev` / `.staging` 后缀；1.0.2 整包 APK 约 96 MB，构建 8 分钟，发布前做包内环境抽查与签名校验。

---

## 6. RN 与 Web 的差异

| 维度 | Web | RN |
|------|-----|-----|
| 渲染 | DOM + CSS | 原生视图 + Yoga（Flex 子集） |
| 样式 | 选择器、级联、继承 | 无选择器，样式对象，默认 column |
| 事件 | 合成事件 | 原生事件封装，手势用 gesture-handler |
| 存储 | localStorage / IndexedDB | AsyncStorage / Keychain / SQLite |
| 网络 | 受同源策略限制 | 无跨域概念，但仍要鉴权与证书校验 |
| 动画 | CSS / requestAnimationFrame | Animated / Reanimated（UI 线程） |
| 调试 | DevTools | Metro、Flipper、Logcat / Xcode Console |

---

## 7. 睡前自测

- [ ] 讲清新旧架构差异，JSI / Fabric / TurboModules / Codegen 各解决什么。
- [ ] 画一遍 RN 启动链路，说出 3 个启动优化点。
- [ ] FlatList 卡顿的 6 个优化手段，结合红尘时间流讲。
- [ ] 原生模块怎么接？权限被拒绝怎么处理？
- [ ] 热更新能改什么、不能改什么？失败怎么回滚？
- [ ] Android 多环境多渠道怎么构建？iOS 怎么灰度？
- [ ] RN 与 Web 的 5 个关键差异。
- [ ] 空尘里你做过的最难的一个 RN 问题是什么，怎么定位的？

> 这场的杀手锏是「空尘从架构到发版都是我做的」。每个问题结尾都往空尘上带，可信度会明显高于纯背题。

**参考答案**

1. 旧架构 JS / Shadow / 原生三线程靠 Bridge 异步通信；新架构 JSI 同步直调、Fabric 渲染、TurboModules 懒加载、Codegen 生成接口。
2. 原生启动 → 加载 Hermes bundle → 执行 JS → 渲染首屏 → 启动图淡出；优化：并行初始化、延迟非关键模块、启动图与首帧衔接。
3. key、`getItemLayout`、`windowSize`、`memo`、分页、图片懒加载；红尘按天分组 + 年份分段 + 游标分页。
4. Native Module 调原生方法，Native Component 嵌原生视图；权限被拒要解释用途并引导去设置。
5. 热更能改 JS 与资源，不能改原生代码、权限、SDK；校验失败或启动失败回滚内置包。
6. Android 用 env × dist 双维度 flavor，`applicationId` 按环境加后缀；iOS 用 TestFlight 灰度。
7. 无 DOM / CSS、Flex 默认 column、单位是 dp、无同源策略、动画与调试方案不同。
8. 例：空尘启动闪烁，原因是隐私 / 语言 / 模式串行读；改成 `Promise.all` 并行读、读完再渲染，启动图等导航 ready 后淡出。
