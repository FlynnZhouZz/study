# React 状态管理与工程化

> 对应复习清单：3.3 状态管理与工程
>
> 面试定位：P0，二面会问「你的项目状态怎么管的、为什么这么选」。
>
> 用法：先记选型表，再准备 CRM / 8MILE / 空尘三个例子。

## 1. 状态分类与选型

| 状态类型 | 例子 | 方案 |
|----------|------|------|
| 组件本地 | 弹窗开关、输入值 | `useState` / `useReducer` |
| 跨组件少量 | 主题、当前用户 | 状态提升 / Context |
| 全局业务 | 登录态、权限、购物车 | Redux Toolkit / Zustand |
| 服务端数据 | 列表、详情、配置 | TanStack Query / SWR |
| URL 状态 | 筛选、分页、Tab | 路由 search params |

**核心原则**：服务端数据不要塞进 Redux。缓存、重试、失效、去重这些交给查询库，Redux 只存「客户端拥有的状态」。

**项目挂钩**：

- CRM：TanStack Query 管客户列表 / 详情缓存，RTK 管登录态、权限、全局 UI。
- 8MILE：UmiJS + Dva，model / effects / reducers，老项目典型方案。
- 空尘：RTK 管账号、关怀模式、账本；服务端数据走请求层 + 本地缓存。

---

## 2. Context

**问法**：Context 有什么性能问题？

- Provider 的 `value` 每次渲染新建对象时，所有消费者都会重渲染。
- 消费者多、层级深时，一次更新可能引起大面积渲染。

**优化**：

1. `useMemo` 稳定 value。
2. 拆分 Context：用户、主题、权限分开。
3. 把消费者下沉到真正需要的最小组件。
4. 高频变化的值不要放 Context，用订阅式状态库。

```tsx
const value = useMemo(() => ({ user, setUser }), [user]);
return <UserContext.Provider value={value}>{children}</UserContext.Provider>;
```

---

## 3. Redux Toolkit

**单向数据流**：

```text
UI dispatch(action)
  → reducer 计算新 state
  → store 通知订阅者
  → 组件重新渲染
```

**RTK 的简化**：

- `createSlice` 合并 action 与 reducer。
- 内置 Immer，可以写「可变」代码，产出不可变结果。
- `configureStore` 默认带 thunk、DevTools。
- `createAsyncThunk` 处理异步。

**追问**：

| 追问 | 回答 |
|------|------|
| 为什么不可变更新 | 引用变化才能让 `memo` / `useSelector` 判断更新 |
| `useSelector` 怎么优化 | 选择最小切片、`shallowEqual`、避免每次返回新对象 |
| Redux 和 Context 区别 | Context 是传值，Redux 是可预测状态容器 + 中间件 + DevTools |
| 为什么不用 Redux 存服务端数据 | 缓存 / 重试 / 失效要自己写，TanStack Query 更合适 |

---

## 4. 路由

- React Router v6：嵌套路由、`Outlet`、`loader`、`errorElement`。
- 懒加载：`lazy` + `Suspense`，按路由拆包。
- 路由守卫：鉴权在 layout / loader 层统一处理，避免每个页面写。
- URL 状态：筛选、分页、Tab 放 search params，便于分享与刷新恢复。

**项目挂钩**：CRM 的客户详情 / 列表用嵌套路由，权限路由在 layout 层拦截；8MILE 的多语言路由带 locale 前缀。

---

## 5. 性能优化

**定位步骤**：

1. React DevTools Profiler 录制，看哪些组件渲染、为什么渲染、耗时。
2. 区分「渲染次数多」与「单次渲染重」。
3. 先修「不必要的渲染」，再修「昂贵的渲染」。

**手段**：

| 问题 | 手段 |
|------|------|
| 子组件无谓渲染 | `React.memo` + 稳定 props |
| 大列表 | 虚拟滚动、分页、行 memo |
| 昂贵计算 | `useMemo` |
| 输入卡顿 | 防抖 / `useDeferredValue` |
| 首屏慢 | 路由懒加载、按需引入、图片懒加载 |
| Context 扩散 | 拆分 + value 稳定 + 消费者下沉 |

**注意**：`memo` 不是越多越好，props 比较也有成本；先测量再优化。

---

## 6. 工程化

### 6.1 Vite 与 Webpack

| 维度 | Vite | Webpack |
|------|------|---------|
| 开发 | 原生 ESM + 预构建，启动快 | 打包后启动，较慢 |
| 生产 | Rollup 打包 | 自身打包 |
| 生态 | 新项目主流 | 成熟、插件多 |
| 配置 | 简单 | 灵活但复杂 |

### 6.2 TypeScript

| 问题 | 答案 |
|------|------|
| `interface` vs `type` | interface 可合并、适合对象；type 支持联合 / 映射 / 条件 |
| 泛型 | 表达输入输出关系，如 `api<T>()`、`useState<T>` |
| 类型收窄 | `typeof` / `in` / 字面量 / 类型守卫 |
| 工具类型 | `Partial`、`Pick`、`Omit`、`Record`、`ReturnType` |

### 6.3 质量保障

- ESLint + Prettier 统一风格。
- `tsc --noEmit` 类型检查。
- 单元测试（Jest / Vitest）+ 关键流程测试。
- CI：安装 → lint → typecheck → test → build。
- 提交规范、代码评审、按需引入与包体积分析。

**项目挂钩**：空尘用 4 空格、样式统一 `src/styles`、i18n 中英 key 对齐测试、`typecheck/lint/test` 收尾；CRM 用 AGENTS.md 约束 AI 生成代码，再走四道验证。

---

## 7. 60 秒问答卡

| 问题 | 答案 |
|------|------|
| 状态怎么分类 | 本地 / 跨组件 / 全局 / 服务端 / URL |
| 服务端数据放哪 | TanStack Query / SWR，不放 Redux |
| Context 性能问题 | value 变化导致所有消费者重渲染 |
| Redux 单向数据流 | dispatch → reducer → store → 渲染 |
| 为什么不可变更新 | 引用变化才能判断更新 |
| 路由守卫放哪 | layout / loader 统一处理 |
| 性能怎么定位 | Profiler 看渲染原因与耗时 |
| Vite 为什么快 | 原生 ESM + 预构建，按需编译 |

---

## 8. 睡前自测

- [ ] 画出你项目里的状态分层，说明每层用什么。
- [ ] 解释 Context 的重渲染问题与三种优化。
- [ ] 说出 Redux 单向数据流与 RTK 的简化点。
- [ ] 解释为什么服务端数据不用 Redux 存。
- [ ] 说出路由懒加载与守卫的实现位置。
- [ ] 说出性能定位的完整步骤。
- [ ] 对比 Vite 与 Webpack。
- [ ] 结合 CRM 讲一次工程化实践。

> 二面问状态管理，本质是在问「你有没有架构判断」，不要只报库名。

**参考答案**

1. 组件本地 `useState`；跨组件 Context；全局业务 RTK；服务端数据 TanStack Query；URL 状态放 search params。
2. value 新引用导致所有消费者重渲染；用 `useMemo` 稳定 value、拆分 Context、消费者下沉。
3. dispatch → reducer → store 通知 → 渲染；RTK 用 `createSlice` 合并 action / reducer，内置 Immer。
4. 服务端数据需要缓存、重试、失效、去重，Redux 手写成本高，查询库更合适。
5. 路由级 `lazy` + `Suspense` 拆包；守卫放 layout / loader 统一处理，避免每页重复。
6. Profiler 录制 → 找渲染原因 → 先修不必要渲染 → 再修昂贵渲染 → 压测对比。
7. Vite 用原生 ESM + 预构建，开发启动快；Webpack 生态成熟、配置更灵活。
8. CRM 用 TanStack Query + RTK + 统一响应 + AGENTS.md 约束 + lint / typecheck / test / build 四道验证。
