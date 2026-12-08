# React 渲染机制

> 对应复习清单：3.1 渲染机制
>
> 面试定位：P0，React 是 RN 的底座，二面会借它判断你的功底。
>
> 用法：能画出 Fiber 更新流程；每个概念配一个 CRM / 空尘的例子。

## 1. 从 JSX 到页面

### 1.1 JSX 本质

```tsx
const el = <div className="box">hello</div>;

// 编译后（自动 runtime）
const el = jsx('div', { className: 'box', children: 'hello' });
```

- JSX 只是语法糖，产出 React Element：不可变对象，描述「UI 应该是什么样」。
- Element 不是 DOM，也不是组件实例；它只是描述。
- 组件函数执行后返回 Element 树，React 再把它协调成宿主视图（DOM / RN 原生视图）。

### 1.2 渲染流程

```text
setState / props 变化
  → 调度（按优先级分配 lane）
  → render 阶段：构建 workInProgress Fiber 树，diff 出变更
  → commit 阶段：一次性提交
      ├─ before mutation
      ├─ mutation（DOM 操作 / 原生视图操作）
      └─ layout（useLayoutEffect）
  → 浏览器绘制
  → useEffect（异步，绘制后）
```

**关键点**：

- render 阶段可中断、可恢复、可丢弃；不能有副作用。
- commit 阶段不可中断，保证 UI 一致。
- `useEffect` 在绘制后异步执行；`useLayoutEffect` 在绘制前同步执行。

### 1.3 Fiber 是什么

- 把递归的调用栈改造成链表结构，每个节点是一个工作单元。
- 支持时间切片：一帧内做不完就暂停，让出主线程。
- 支持优先级：输入 / 动画优先，数据请求 / 过渡更新靠后。
- 双缓存：current 树与 workInProgress 树交替，减少视图抖动。

**追问**：

| 追问 | 回答 |
|------|------|
| Fiber 解决了什么 | 长任务阻塞主线程、无法优先级调度、无法中断 |
| React 18 并发是什么 | 可中断渲染 + 自动批处理 + transition / Suspense |
| 为什么 render 不能有副作用 | 可能被多次执行、被中断丢弃，导致重复请求 / 状态错乱 |
| StrictMode 为什么执行两次 | 开发环境帮发现副作用，生产不会 |

---

## 2. Diff 与 key

### 2.1 同层比较

- React 只做同层比较，不跨层移动；跨层视为删除 + 新建。
- 类型不同：直接替换整棵子树。
- 类型相同：复用节点，比较属性，递归子节点。

### 2.2 key 的作用

- key 帮 React 识别「这是同一个节点」，从而复用 state 与 DOM。
- 列表增删排序时，用 index 当 key 会导致节点错位、输入框内容串行、动画错乱。
- key 要稳定、唯一、可预测，优先用业务 ID。

```tsx
// 错误：删除第一项后，后面的 index 全部变化
items.map((item, i) => <Row key={i} data={item} />);

// 正确
items.map(item => <Row key={item.id} data={item} />);
```

**项目挂钩**：空尘红尘时间流按业务 ID 做 key；CRM 客户列表分页切换时保持 key 稳定，避免行内编辑状态错乱。

---

## 3. 批处理与更新

### 3.1 批处理

- React 18 起，事件、Promise、setTimeout 里的多次 setState 自动合并为一次渲染。
- 需要立即同步刷新用 `flushSync`，但要谨慎，会阻塞。
- 函数式更新 `setX(v => v + 1)` 基于最新值，避免闭包旧值。

### 3.2 状态更新是异步的

```tsx
setCount(count + 1);
console.log(count); // 还是旧值
```

- 更新是「排队」，不是立即改值。
- 需要读最新值用函数式更新，或在 effect 里读。

---

## 4. 事件与表单

### 4.1 合成事件

- React 把原生事件包装成合成事件，跨浏览器一致。
- React 17 起统一委托到根容器，不再挂 document；事件池已取消。
- 事件处理函数里的 `this` 在函数组件里不涉及，类组件需要绑定。

### 4.2 受控与非受控

| 类型 | 特点 | 场景 |
|------|------|------|
| 受控 | 值由 state 驱动 | 表单校验、联动、格式化 |
| 非受控 | `ref` 取值 | 简单表单、非 React 集成、大表单性能 |

**项目挂钩**：CRM 的筛选表单用受控组件，便于「重置 / 回填 / 联动」；空尘的部分输入用非受控 + ref，减少每次输入的重渲染。

---

## 5. 其他渲染相关

| 主题 | 要点 |
|------|------|
| Portals | 渲染到 DOM 其他位置，事件仍按 React 树冒泡；弹层常用 |
| Error Boundary | 只能捕获渲染 / 生命周期错误，捕获不了事件、异步、SSR |
| Suspense / lazy | 代码分割 + 加载占位；数据请求配合框架能力 |
| SSR / RSC | 首屏与 SEO；RSC 是服务端组件，和客户端组件边界要分清 |
| React 19 | `use`、Actions、`ref` 作为 prop、编译器（了解） |

**错误边界示例**：

```tsx
class ErrorBoundary extends React.Component {
    state = { hasError: false };
    static getDerivedStateFromError() { return { hasError: true }; }
    componentDidCatch(error, info) { report(error, info); }
    render() { return this.state.hasError ? <Fallback /> : this.props.children; }
}
```

**项目挂钩**：空尘根组件外层包了 ErrorBoundary，初始化异常时展示兜底页和重试按钮。

---

## 6. 60 秒问答卡

| 问题 | 答案 |
|------|------|
| JSX 是什么 | `createElement` / `jsx` 的语法糖，产出不可变 Element |
| Fiber 解决什么 | 可中断、可优先级调度、避免长任务阻塞 |
| render 和 commit 区别 | render 可中断、算变更；commit 不可中断、提交视图 |
| 双缓存 | current 与 workInProgress 交替 |
| key 为什么不能用 index | 增删排序会错位，state 与 DOM 复用错误 |
| 批处理 | React 18 自动合并多次 setState |
| 受控 vs 非受控 | state 驱动 vs ref 取值 |
| 错误边界捕获什么 | 渲染 / 生命周期错误，不捕获事件 / 异步 |

---

## 7. 睡前自测

- [ ] 画出 setState → render → commit → effect 的时序。
- [ ] 解释 Fiber 链表与双缓存。
- [ ] 解释 key 的作用，举一个 index key 出错的例子。
- [ ] 解释 React 18 批处理与 `flushSync`。
- [ ] 说出受控与非受控的取舍。
- [ ] 错误边界为什么捕获不了异步错误？
- [ ] 结合 CRM / 空尘讲一次渲染优化。

> 渲染机制是 React 的地基，答得清楚，后面的 Hooks 和性能优化才有说服力。

**参考答案**

1. `setState` → 调度 → render（可中断，diff）→ commit（before mutation / mutation / layout）→ 绘制 → `useEffect`。
2. Fiber 链表化支持中断与优先级；current / workInProgress 双缓存交替；key 帮 React 识别节点身份、复用 state 与视图。
3. 用 index 当 key，删除第一项后后续 key 全部变化，React 会错误复用节点，出现输入框内容串行、动画错乱。
4. React 18 自动合并事件、Promise、`setTimeout` 中的多次 setState；`flushSync` 强制同步刷新，但会阻塞。
5. 受控由 state 驱动，适合校验与联动；非受控用 ref 取值，适合简单表单或非 React 集成。
6. 错误边界只包住渲染与生命周期；事件、异步、SSR 错误不在 React 渲染调用栈里，捕获不到。
7. 空尘行组件 `memo` + 稳定 key + 图片懒加载；CRM 筛选 / 搜索用 `useDeferredValue` 或防抖。
