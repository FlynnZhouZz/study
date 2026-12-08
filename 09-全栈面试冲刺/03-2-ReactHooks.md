# React Hooks 原理与实战

> 对应复习清单：3.2 Hooks
>
> 面试定位：P0，闭包陷阱、useEffect 时序、Hooks 规则是高频追问。
>
> 用法：先讲链表原理，再把每个 Hook 配一个项目例子。

## 1. Hooks 为什么存在

- 类组件逻辑分散在生命周期里，复用困难。
- Hooks 让「状态逻辑」按功能聚合，可抽取自定义 Hook。
- 函数组件 + Hooks 成为 React 主流写法。

**问法**：Hooks 为什么不能写在条件 / 循环里？

**60 秒骨架**：Hooks 以链表形式挂在 Fiber 的 `memoizedState` 上，每次渲染按调用顺序依次取用。条件或循环会改变顺序，导致 state 与 Hook 错位。规则是只在顶层调用，ESLint 插件负责检查。

```text
Fiber.memoizedState → hook1 → hook2 → hook3 → ...
```

---

## 2. 常用 Hook

### 2.1 useState

```tsx
const [count, setCount] = useState(0);

setCount(count + 1);      // 基于当前渲染的旧值
setCount(c => c + 1);     // 函数式更新，基于最新值
```

- 更新是异步批处理的；不要更新后立刻读 state。
- 对象 / 数组更新要返回新引用，不能直接改。
- 初始值开销大时用惰性初始化：`useState(() => expensive())`。

### 2.2 useEffect

**执行时机**：commit 之后、浏览器绘制后异步执行；清理函数在下一次 effect 前或卸载时执行。

| 依赖写法 | 行为 |
|----------|------|
| 不写 | 每次渲染后都执行 |
| `[]` | 只在挂载时执行一次 |
| `[a, b]` | a 或 b 变化时执行 |

**常见坑**：

- 依赖缺失导致闭包旧值。
- 对象 / 函数依赖每次都是新引用，导致无限执行。
- 异步请求没取消，组件卸载后 setState。
- 清理函数没写，定时器 / 监听泄漏。

```tsx
useEffect(() => {
    let cancelled = false;
    fetchData(id).then(data => {
        if (!cancelled) setData(data);
    });
    return () => { cancelled = true; };
}, [id]);
```

### 2.3 useLayoutEffect

- 在 DOM 更新后、浏览器绘制前同步执行。
- 适合测量布局、滚动定位、避免闪烁。
- 大量计算会阻塞绘制，慎用。

**问法**：useEffect 和 useLayoutEffect 区别？——前者绘制后异步，后者绘制前同步；需要读布局并立即改 UI 时用后者。

### 2.4 useMemo / useCallback

```tsx
const sorted = useMemo(() => list.slice().sort(cmp), [list]);
const onSelect = useCallback(id => setSelected(id), []);
```

- `useMemo` 缓存计算结果；`useCallback` 缓存函数引用。
- 主要收益：避免昂贵计算、稳定 props 让 `memo` 生效、稳定 effect 依赖。
- 滥用有成本：比较依赖也要花钱，简单计算不值得。

### 2.5 useRef

| 用途 | 示例 |
|------|------|
| 引用 DOM / 原生组件 | `inputRef.current.focus()` |
| 跨渲染保存可变值 | 定时器 ID、上一次的值、最新回调 |

```tsx
const latestOnChange = useRef(onChange);
latestOnChange.current = onChange;
```

- 修改 `ref.current` 不会触发渲染。
- 适合存「不需要驱动 UI」的值。

### 2.6 useReducer / useContext

- `useReducer`：复杂状态机，更新逻辑集中，适合多字段联动。
- `useContext`：跨层级取值；value 变化会让所有消费者重渲染。

---

## 3. 闭包陷阱（必考）

**场景**：定时器 / 事件监听里拿到首次渲染的 state。

```tsx
// 问题
useEffect(() => {
    const timer = setInterval(() => setCount(count + 1), 1000);
    return () => clearInterval(timer);
}, []);
```

**三种解法**：

1. 函数式更新：`setCount(c => c + 1)`。
2. 补全依赖：`[count]`，但会重建定时器。
3. ref 保存最新值：

```tsx
const countRef = useRef(count);
countRef.current = count;

useEffect(() => {
    const timer = setInterval(() => setCount(countRef.current + 1), 1000);
    return () => clearInterval(timer);
}, []);
```

**项目挂钩**：空尘的聊天重连 / 轮询用 ref 保存最新会话 ID，避免依赖变化导致连接反复重建。

---

## 4. 自定义 Hook

**原则**：

- 以 `use` 开头，内部可以调用其他 Hook。
- 只封装「可复用的状态逻辑」，不封装 UI。
- 返回值和副作用要清晰，避免隐藏请求。

```tsx
function useDebouncedValue<T>(value: T, delay = 300) {
    const [debounced, setDebounced] = useState(value);
    useEffect(() => {
        const timer = setTimeout(() => setDebounced(value), delay);
        return () => clearTimeout(timer);
    }, [value, delay]);
    return debounced;
}
```

**项目挂钩**：CRM 的搜索防抖、空尘的键盘避让 / 权限申请都可以抽成 Hook。

---

## 5. 并发相关 Hook

| Hook | 场景 |
|------|------|
| `useTransition` | 把非紧急更新标记为 transition，保证输入流畅 |
| `useDeferredValue` | 延迟某个值，适合搜索联想、大列表过滤 |
| `Suspense` | 配合 lazy / 数据请求展示 fallback |

```tsx
const [isPending, startTransition] = useTransition();
startTransition(() => setKeyword(value));
```

**注意**：transition 不是防抖，它只是降低优先级；请求仍要自己控制。

---

## 6. 60 秒问答卡

| 问题 | 答案 |
|------|------|
| Hooks 为什么不能条件调用 | 链表按顺序存储，顺序变化会错位 |
| useEffect 依赖为空 | 只挂载执行一次 |
| 不写依赖 | 每次渲染后都执行 |
| layoutEffect 与 effect | 绘制前同步 vs 绘制后异步 |
| 闭包陷阱三种解法 | 函数式更新、补依赖、ref |
| useMemo 与 useCallback | 缓存值 vs 缓存函数引用 |
| ref 改值会渲染吗 | 不会 |
| 自定义 Hook 原则 | use 开头、只封装逻辑、职责清晰 |

---

## 7. 睡前自测

- [ ] 解释 Hooks 链表与调用顺序规则。
- [ ] 说出 useEffect 的三种依赖写法与清理时机。
- [ ] 写一个带取消的异步请求 effect。
- [ ] 解释闭包陷阱，写出三种解法。
- [ ] 说出 useMemo / useCallback 的真实收益与滥用成本。
- [ ] 写一个 useDebouncedValue。
- [ ] 解释 useTransition 与防抖的区别。
- [ ] 结合空尘讲一次 Hooks 踩坑。

> 回答 Hooks 题时，能说出「为什么」比说出 API 更重要。

**参考答案**

1. Hooks 以链表挂在 Fiber 上，按调用顺序取用；条件 / 循环会改变顺序，导致 state 与 Hook 错位。
2. 不写依赖：每次渲染后执行；`[]`：只挂载执行一次；`[a, b]`：a 或 b 变化时执行；清理函数在下一次 effect 前或卸载时执行。
3. 用 `cancelled` 标志 + 清理函数，组件卸载后不再 setState。
4. 定时器 / 监听里拿到首次渲染的旧 state；解法：函数式更新、补全依赖、用 ref 保存最新值。
5. 避免昂贵计算、稳定 props 让 `memo` 生效；简单计算和频繁变化的依赖，比较成本可能高于收益。
6. 见 4 节的 `useDebouncedValue`：用 `setTimeout` + 清理函数延迟更新值。
7. transition 只是降低更新优先级，不阻止请求；防抖是延迟触发，两者可叠加。
8. 空尘聊天重连用 ref 保存最新会话 ID，避免依赖变化导致连接反复重建。
