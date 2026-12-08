# ThinkPHP 8 框架

> 对应复习清单：2.4 框架
>
> 面试定位：P0，你的主栈，必须能把生命周期、容器、ORM、中间件讲成一条线。
>
> 用法：先讲生命周期，再讲「一个请求在 CRM 里怎么走」，最后补 Laravel 对照。

## 1. 生命周期

**问法**：ThinkPHP 一次请求的流程？

```text
public/index.php
  → 加载 Composer / 框架
  → App 初始化（多应用解析）
  → 全局中间件
  → 路由匹配
  → 应用中间件
  → 控制器
  → 依赖注入 / 模型 / 服务
  → 响应对象
  → 中间件后置
  → 输出
```

**追问**：

| 追问 | 回答 |
|------|------|
| 多应用怎么工作 | `app/admin`、`app/kc` 各自有控制器、路由、配置；公共代码放 `app/common` |
| 中间件执行顺序 | 全局 → 应用 → 路由；前置按注册顺序，后置逆序 |
| 路由有哪几种 | 定义路由、注解路由、规则路由；RESTful 用 `Route::resource` |
| 异常怎么处理 | 框架异常处理 + 自定义 `render`，统一转 JSON 响应 |

**项目挂钩**：CRM 用 `app/admin` 做后台接口，登录、权限、跨域、日志都是中间件；控制器只做参数校验和响应。

---

## 2. 容器、依赖注入与门面

### 2.1 容器

- 容器负责「绑定」与「解析」：把类或接口绑定到实现，需要时自动实例化。
- 依赖注入：控制器构造函数声明依赖，容器自动注入。
- 适合放服务类、第三方客户端、配置对象。

```php
// 绑定
$this->app->bind(PaymentGateway::class, WechatPay::class);

// 控制器注入
public function __construct(private PaymentGateway $gateway) {}
```

### 2.2 门面（Facade）

- 门面是静态代理：`Db::table()` 实际调用容器里的 `db` 实例。
- 通过 `__callStatic` 转发，所以能在任何地方静态调用。
- 好处是写法简洁；坏处是依赖不显式、测试时要 mock 容器。

**追问**：门面和依赖注入怎么选？——业务代码优先注入，便于测试；框架级工具用门面。

---

## 3. ORM 与数据库

### 3.1 模型

| 能力 | 说明 |
|------|------|
| 关联 | `hasOne` / `hasMany` / `belongsTo` / `belongsToMany` |
| 软删除 | trait，查询自动带 `deleted_at is null`，`withTrashed` 查已删 |
| 自动时间戳 | `create_time` / `update_time` 自动写入 |
| 获取器 / 修改器 | 字段格式化、加密、类型转换 |
| 作用域 | 常用查询条件封装，避免重复 |

### 3.2 事务与锁

```php
Db::transaction(function () use ($orderNo) {
    $order = Order::where('order_no', $orderNo)->lock(true)->find();
    // 状态机流转
});
```

- 事务内不要做 RPC / 发消息等长耗时操作。
- `lock(true)` 是 `for update`，必须在事务内。
- 批量操作用分批 + 短事务，避免大事务锁表。

### 3.3 查询优化

- 避免 N+1：用 `with` 预加载关联。
- 只查需要的字段：`field('id,name')`。
- 列表分页用 `paginate`，深分页改游标。
- 复杂统计下沉到 SQL，不要拉全量到 PHP 里算。

**项目挂钩**：CRM 的客户列表用 `with` 预加载账号与标签，避免循环查库；导出用 `chunk` 分批。

---

## 4. 中间件与请求处理

| 中间件 | 作用 |
|--------|------|
| 鉴权 | 解析 JWT，校验登录态，注入用户上下文 |
| 权限 | 校验权限码 / 角色 |
| 跨域 | 处理 `OPTIONS` 预检与 CORS 头 |
| 日志 | 记录请求、响应、耗时、trace id |
| 限流 | Redis 计数 / 令牌桶 |
| 签名 | 校验时间戳、nonce、HMAC |

**项目挂钩**：CRM 的接口链路是「CORS → 日志 → 鉴权 → 权限 → 控制器」，导出接口额外加限流与审计。

---

## 5. 验证、异常与统一响应

- 验证器：`validate` 规则 + 场景，失败抛异常。
- 全局异常处理：业务异常、参数异常、系统异常分别映射错误码。
- 统一响应：`code / message / data / trace_id`；前端只展示服务端 `message`。
- 不要在控制器里 `try/catch` 所有异常，交给全局处理。

```php
// 统一响应
return json(['code' => 0, 'message' => 'ok', 'data' => $data]);
```

---

## 6. 迁移、种子与多环境

- 数据库结构变更一律走 `database/migrations`，禁止手改生产库。
- 种子 / 权限数据用 `php think permission:seed` 之类幂等命令。
- 多环境：`.env` 区分 dev / staging / prod；敏感配置不进仓库。
- 部署：`composer install --no-dev` + `php think migrate:run` + 清缓存。

**项目挂钩**：空尘服务端用 ThinkPHP 8 多应用，迁移统一跑 `php think migrate:run`，权限数据幂等注入。

---

## 7. 队列与定时任务

- 队列：`think-queue`，适合发邮件、导出、回调重试、异步任务。
- 失败重试 + 死信；任务要幂等。
- 定时任务：`crontab` 调 `php think` 命令，或框架调度；避免重叠执行（加锁）。

**项目挂钩**：CRM 的同步任务、8MILE 的查单补偿都适合放队列 / 定时任务，失败可重试。

---

## 8. Laravel 对照（P1，问再说）

| 维度 | ThinkPHP | Laravel |
|------|----------|---------|
| 容器 | 内置容器 + 门面 | 服务容器 + 服务提供者 |
| ORM | 模型 + 查询构造器 | Eloquent |
| 路由 | 路由文件 / 注解 | 路由文件 |
| 迁移 | think-migration | Artisan migrate |
| 队列 | think-queue | Horizon / Queue |
| 模板 | Think 模板 | Blade |

不要主动展开 Laravel，除非面试官问「你了解 Laravel 吗」。

---

## 9. 60 秒问答卡

| 问题 | 答案 |
|------|------|
| TP 生命周期 | 入口 → 初始化 → 中间件 → 路由 → 控制器 → 响应 |
| 容器作用 | 绑定与解析，依赖注入 |
| 门面原理 | `__callStatic` 转发到容器实例 |
| 中间件顺序 | 全局 → 应用 → 路由，后置逆序 |
| 事务怎么写 | `Db::transaction`，异常回滚 |
| 软删除 | trait + `deleted_at`，`withTrashed` 查已删 |
| N+1 怎么解 | `with` 预加载 |
| 迁移怎么做 | migrations + `migrate:run`，禁止手改库 |

---

## 10. 睡前自测

- [ ] 画出 ThinkPHP 一次请求的完整链路。
- [ ] 解释容器、依赖注入、门面的关系。
- [ ] 说出 4 种模型关联与使用场景。
- [ ] 写一个事务 + 行锁的订单状态流转。
- [ ] 说出 5 个常用中间件及顺序。
- [ ] 解释 N+1 与预加载。
- [ ] 说出迁移与多环境部署流程。
- [ ] 结合 CRM 讲一次完整接口链路。

> 主栈题不要只背框架 API，要讲「我为什么这么分层、权限和事务落在哪」。

**参考答案**

1. 入口 `public/index.php` → 框架加载 → 应用初始化 / 多应用解析 → 全局中间件 → 路由 → 应用中间件 → 控制器 → 模型 / 服务 → 响应 → 中间件后置。
2. 容器负责绑定、解析与自动注入；门面是静态代理，`__callStatic` 把调用转发到容器实例。
3. `hasOne` 一对一；`hasMany` 一对多；`belongsTo` 从属；`belongsToMany` 多对多（如客户 - 标签）。
4. `Db::transaction(function () { $order = Order::where('order_no', $no)->lock(true)->find(); /* 状态流转 */ });`
5. 鉴权、权限、跨域、日志、限流 / 签名；顺序全局 → 应用 → 路由，后置逆序。
6. N+1 是循环里逐条查关联；用 `with(['tags'])` 预加载，一次查完。
7. 迁移文件入库 → `php think migrate:run` → `.env` 区分环境 → `composer install --no-dev` → 清缓存。
8. CORS → 日志 → 鉴权 → 权限 → 控制器校验 → 服务 / 事务 → 统一响应。
