# React P0 复习

> 适用：百农社 二轮技术面（现场）
>
> 范围：渲染机制、Fiber、Hooks、状态管理、性能优化、TS 与工程化
>
> 原则：React 是 RN 的底座，面试官会借 React 判断你 RN 的功底，答案要能往 RN 上迁移。

## 0. 这场的 React 考法

JD 要求「JavaScript、HTML、CSS 及现代框架 React.js」，岗位又是 RN，所以 React 不会单独考八股，更可能问：

- 你在 CRM / 空尘里怎么做状态管理的？为什么选它？
- 列表卡顿 / 重渲染你怎么定位？
- Hooks 的闭包问题你踩过吗？

准备方式：**每个概念都准备一个项目里的例子**，而不是只背定义。

---

## 1. 渲染机制

### 1.1 从 setState 到页面更新

**问法**：React 的渲染流程是什么？Fiber 解决什么问题？

**60 秒骨架**：

1. `setState` 触发调度，按优先级进入 lane。
2. render 阶段：从根节点构建 workInProgress 树，做 diff，算出需要变更的 Fiber；这一阶段**可中断、可恢复**。
3. commit 阶段：把变更一次性提交到宿主（DOM / RN 原生视图），执行 `useLayoutEffect`，再绘制，最后执行 `useEffect`。
4. Fiber 是链表化的调用栈，让渲染工作可以切片、暂停、按优先级调度，避免长任务卡住主线程。

```text
setState → schedule → render（可中断，diff）→ commit（不可中断，DOM）
                                          ├─ before mutation
                                          ├─ mutation
                                          └─ layout → paint → passive effects
```

**追问**：

| 追问 | 回答 |
|------|------|
| 双缓存是什么 | current 树与 workInProgress 树交替，减少 DOM 操作 |
| diff 为什么是同层比较 | 跨层移动成本高，同层 + key 已经覆盖绝大多数场景 |
| key 的作用 | 帮 React 识别节点身份，稳定 key 才能复用；用 index 在增删排序时会错位 |
| React 18 批处理 | 事件、Promise、setTimeout 里的多次 setState 自动合并；需要同步刷新用 `flushSync` |
| StrictMode 为什么执行两次 | 开发环境帮发现副作用与不规范的生命周期，生产不会 |

**项目挂钩**：空尘的红尘时间流按天分组，列表 item 用业务 ID 做 key；数据刷新时用不可变更新，避免整棵列表重渲染。

### 1.2 事件与受控组件

- 合成事件：React 17 起统一委托到根容器，不再挂 document；事件池已取消。
- 受控：值由 state 驱动，适合表单校验；非受控：`ref` 取值，适合简单 / 非 React 表单集成。
- `useImperativeHandle` + `forwardRef` 暴露命令式方法（聚焦、滚动、播放）。

---

## 2. Hooks

### 2.1 原理与规则

**问法**：为什么 Hooks 不能写在条件里？

**60 秒骨架**：Hooks 以链表形式挂在 Fiber 的 `memoizedState` 上，每次渲染按**调用顺序**依次取用。条件 / 循环会改变顺序，导致 state 与 Hook 错位。所以规则是「只在顶层调用」，ESLint 插件负责兜底。

### 2.2 常用 Hook 速答

| Hook | 关键点 |
|------|--------|
| `useState` | 函数式更新 `setX(v => v + 1)` 解决闭包旧值；更新是异步批处理 |
| `useEffect` | commit 后异步执行；清理函数在下一次 effect 前或卸载时执行；依赖数组控制触发 |
| `useLayoutEffect` | 绘制前同步执行，适合测量布局、避免闪烁；RN 里同样可用但慎用 |
| `useMemo` | 缓存计算结果，依赖不变才复用；不是所有计算都值得 |
| `useCallback` | 缓存函数引用，配合 `memo` 子组件或 effect 依赖 |
| `useRef` | 跨渲染保存可变值；引用 DOM / 原生组件 |
| `useReducer` | 复杂状态机，更新逻辑集中 |
| `useContext` | 跨层级取值；value 变化会让所有消费者重渲染 |

**闭包陷阱（高频）**：

```tsx
// 问题：定时器 / 事件监听里拿到的是首次渲染的 count
useEffect(() => {
    const timer = setInterval(() => setCount(count + 1), 1000);
    return () => clearInterval(timer);
}, []);

// 解法一：函数式更新
setCount(c => c + 1);

// 解法二：把依赖补全（会重建定时器）
useEffect(() => { ... }, [count]);

// 解法三：用 ref 保存最新值
const countRef = useRef(count);
countRef.current = count;
```

**项目挂钩**：空尘的消息轮询 / 聊天连接里，用 ref 保存最新会话 ID，避免 effect 依赖变化导致反复重连。

### 2.3 并发特性

| API | 场景 |
|-----|------|
| `useTransition` | 把非紧急更新标记为 transition，保证输入不卡 |
| `useDeferredValue` | 让某个值延迟更新，适合搜索联想、长列表过滤 |
| `Suspense` | 配合懒加载 / 数据请求展示 fallback |
| `lazy` | 路由级代码分割 |

**项目挂钩**：CRM 的客户筛选 / 搜索输入用 `useDeferredValue` 或防抖，避免每敲一个字就重算大列表。

---

## 3. 状态管理

### 3.1 怎么选

| 状态类型 | 方案 |
|----------|------|
| 组件本地 | `useState` / `useReducer` |
| 少量跨组件 | 状态提升 / Context |
| 全局业务状态 | Redux Toolkit / Zustand |
| 服务端数据 | TanStack Query / SWR（缓存、重试、失效） |

**Context 的性能问题**：Provider 的 value 每次渲染都是新对象时，所有消费者都会重渲染。解法：拆分 Context、`useMemo` 稳定 value、把消费者下沉到需要的地方。

**项目挂钩**：

- CRM：TanStack Query 管列表 / 详情缓存与失效，Redux Toolkit 管登录态、权限、全局 UI。
- 8MILE：UmiJS + Dva（model / effects / reducers），老项目典型方案。
- 空尘：Redux Toolkit 管账号、关怀模式、账本；服务端数据走请求层 + 本地缓存。

### 3.2 Redux 单向数据流

`dispatch(action) → reducer 生成新 state → 订阅者更新`。RTK 用 `createSlice` 合并 action 与 reducer，内置 Immer 支持「可变写法、不可变结果」。中间件处理异步 / 日志。

**追问**：为什么不可变更新？——引用变化才能让 `memo` / `useSelector` 判断更新；直接改对象会导致旧引用不变、不触发渲染。

---

## 4. 性能优化

**问法**：React 页面卡，你怎么定位和优化？

**60 秒骨架**：

1. 先用 React DevTools Profiler 看哪些组件渲染、为什么渲染、耗时多少。
2. 区分「渲染次数多」和「单次渲染重」：前者靠 `memo` / 稳定 props / 状态下沉，后者靠虚拟列表、拆分、缓存计算。
3. 列表：稳定 key、虚拟滚动、分页、行组件 `memo`。
4. 输入：防抖 / `useDeferredValue`，避免每个字符触发大计算。
5. 打包：路由懒加载、按需引入、分析包体积。

**优化清单**：

- `React.memo` + 稳定 props（`useCallback` / `useMemo`）
- 状态下沉，别让整个页面为一个输入框重渲染
- Context 拆分，value 稳定
- 长列表虚拟化（Web：react-window；RN：FlatList 优化）
- 图片懒加载、尺寸按需
- 路由级 code splitting
- 避免在 render 里创建大对象 / 大数组

**反问准备**：`memo` 越多越好吗？——不是，比较 props 也有成本；只在渲染确实昂贵且 props 稳定时用。

---

## 5. 其他高频

| 主题 | 要点 |
|------|------|
| 错误边界 | 只能捕获渲染 / 生命周期错误，捕获不了事件、异步、SSR |
| Portals | 渲染到 DOM 其他位置，事件仍按 React 树冒泡；弹层常用 |
| Suspense / lazy | 代码分割 + 加载占位；数据请求配合框架能力 |
| React 19（了解） | `use`、Actions、`ref` 作为 prop、编译器（React Compiler） |
| 受控 vs 非受控 | 表单校验用受控；大表单 / 非 React 集成用非受控 |
| 合成事件 | 委托到根容器，跨端一致；RN 里是原生事件封装 |

**TS 速答**：

| 问题 | 答案 |
|------|------|
| `interface` vs `type` | interface 可声明合并、适合对象；type 支持联合 / 映射 / 条件类型 |
| 泛型 | 用类型参数表达「输入输出关系」，如 `useState<T>`、`api<T>` |
| 类型收窄 | `typeof` / `in` / 字面量 / 自定义类型守卫 |
| 常用工具类型 | `Partial`、`Pick`、`Omit`、`Record`、`ReturnType` |

**工程化**：Vite 开发用原生 ESM + 预构建，启动快；Webpack 生态成熟、配置灵活。生产都要关注拆包、压缩、缓存与 sourcemap。

---

## 6. 睡前自测

- [ ] 画出 setState → render → commit 的流程，指出哪一阶段可中断。
- [ ] 解释 Fiber 与双缓存，为什么 key 不能用 index。
- [ ] 说出 Hooks 链表原理，以及闭包陷阱的三种解法。
- [ ] `useEffect` 与 `useLayoutEffect` 的时序差异，各举一个使用场景。
- [ ] Context 为什么会导致重渲染，怎么优化。
- [ ] 列表卡顿的定位与优化步骤，能结合空尘 / CRM 讲。
- [ ] TanStack Query 与 Redux 的分工，为什么不用 Redux 存服务端数据。
- [ ] `memo` / `useMemo` / `useCallback` 各自解决什么，什么时候不该用。

> 回答 React 问题时，最后一句尽量落到「我在 CRM / 空尘里是怎么用的」，这是二面最想听的。

**参考答案**

1. `setState` 调度 → render 构建 workInProgress 并 diff（可中断）→ commit 提交视图（不可中断）→ 浏览器绘制 → `useEffect`。
2. Fiber 把递归调用栈变成链表，支持中断与优先级调度；current 与 workInProgress 双缓存交替；index key 在增删排序时错位，导致 state 与 DOM 复用错误。
3. Hooks 挂在 Fiber 的 `memoizedState` 链表上，按调用顺序取用；闭包解法：函数式更新、补全依赖、用 ref 保存最新值。
4. `useEffect` 绘制后异步执行；`useLayoutEffect` 绘制前同步执行；测量布局 / 防闪烁用后者，请求 / 订阅用前者。
5. Context 的 value 每次新引用会让所有消费者重渲染；用 `useMemo` 稳定 value、拆分 Context、把消费者下沉。
6. DevTools Profiler 看渲染原因与耗时 → 区分「次数多」和「单次重」→ memo / 稳定 props / 虚拟列表 / 防抖 / 懒加载。
7. TanStack Query 管服务端缓存、重试、失效；Redux 管登录态、权限等客户端状态；服务端数据自己写缓存成本高。
8. `memo` 跳过高价子组件渲染；`useMemo` 缓存值；`useCallback` 缓存函数引用；简单计算、props 不稳定时不该用。
