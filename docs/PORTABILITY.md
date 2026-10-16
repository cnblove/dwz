# 能不能部署到别家免费平台

结论先放前面：**能，但别指望「换个人点一下按钮」就完事。** dwz 的可移植性其实比绝大多数
「边缘全栈」项目好 —— 它对 Cloudflare 的耦合薄得可以数清，但薄不等于零，数据层是那道真正的坎。

这份文档是一次实测盘点的结果：先列出真实耦合点，再按「改造成本」给候选平台排队，
最后给出如果要动手，改造应该按什么顺序切。

## 一、耦合点盘点

代码里 `process.env` 级别的外部依赖只有 7 个名字：

| 依赖 | 出现次数（`src/`） | 性质 |
| --- | --- | --- |
| `env.DB` | 193 | D1，SQLite 方言 |
| `env.VISITOR_SALT` | 4 | 普通 secret |
| `env.SHORT_ORIGIN` / `env.WEB_ORIGIN` | 5 | 普通变量 |
| `env.PASSWORD_ITERATIONS` | 4 | 普通变量 |
| `env.MEDIA` | 2 | R2 对象桶 |
| `env.ASSETS` | 2 | 静态资源绑定 |

再加两处平台专属的小东西：

- `CF-Connecting-IP` / `CF-IPCountry`（`lib/http.js`、`domain/resolve.js`）——
  前者已带 `x-forwarded-for` 兜底，后者取不到就是 `null`，栏目空着而已；
- 邮件通知渠道走 `api.cloudflare.com/.../email/send`（`lib/notify.js`）——
  这个 endpoint 是**可配置字段**，换平台时把 `config.endpoint` 指向别家的发信 API 即可。

### 值得注意的三件事

1. **`CACHE` 那个 KV 命名空间其实没被读过。** `wrangler.toml` 里绑了，`src/` 里一次引用都没有。
   真实用途是「本地开发时 wrangler 起不来还得先建 KV」和文档里的架构图。
   换个平台意味着**这一整块可以不用移植**。
2. **`ASSETS` 只有一层薄壳。** `lib/assets.js` 干的事是「先探一次静态文件，404 再判断是不是后台路由」。
   Cloudflare 的 `run_worker_first` 之所以需要它，是因为同域下后台路由名和短链 slug 都是
   不带扩展名的单段路径，平台分不清。换到能自定义路由的平台，这一层就是一条路由优先级规则。
3. **数据层没被抽象。** 193 处 `env.DB.prepare(...)` 直接写在业务里，
   测试里那层 D1 壳（`test/helpers.js`）是**唯一**存在的适配器。
   移植时要么在 `env.DB` 位置插一个同样的壳（推荐，业务代码一行不动），
   要么把 193 处全改一遍（不推荐）。

SQL 方言方面是好消息：只用 `AUTOINCREMENT` / `ON CONFLICT` / `RETURNING` / `batch`，
没有 D1 专属的 JSON 函数，也没有 FTS。**任何 SQLite 都跑得起来**；换 Postgres 不算难，
但要处理 `AUTOINCREMENT` → `GENERATED ... IDENTITY`、`?` → `$1`、`RETURNING` 的语义差异。

## 二、候选平台排队

按「改动量从少到多」排。

### A. Cloudflare 自家备选（改动接近为零）

Workers 免费额度是 10 万请求/天、D1 5GB、R2 10GB —— 已经是最松的一档。
真有需求的话，变更点是：

- **D1 → Turso / libSQL**：SQLite 语义一致，换一个 `@libsql/client` 的 D1 壳即可；
- **R2 → Backblaze B2 / 任意 S3**：把 `lib/media.js` 里的 `bucket.put/get/delete` 换成 S3 SDK；
- 静态资源可以挪到 Pages / Netlify，Worker 只留接口与跳转。

> 顺带一提：Cloudflare 免费版 Worker 每请求只有 **10ms CPU**，
> 这是 `PASSWORD_ITERATIONS` 默认压在 20000 的原因（见 `lib/crypto.js` 注释）。
> 换平台时记得复核这个值 —— 有的免费 Runtime 限的是墙钟时间而不是 CPU，可以调高。

### B. Deno Deploy + Turso + 任意 S3（改造量中等，最接近「还能叫边缘部署」）

Deno Deploy 免费层跑 Deno.serve，Web 标准 API 与 Workers 高度重合：
`crypto.subtle`、`fetch`、`Request`/`Response` 都现成。
Hono 也是 Deno 一等公民。真正的活是：

1. `env.DB` → `@libsql/client` 壳（SQLite，迁移文件原样可用）；
2. R2 → S3 兼容存储（B2 免费 10GB）；
3. `wrangler.toml` 的 `[assets]` → Deno Deploy 的静态资源 / 再套一层反向路由；
4. 定时巡检 → 外部 Cron（GitHub Actions 定时 curl 一个 `POST /internal/inspect`）。

### C. Vercel / Netlify 免费层（改动量大）

**不建议把跳转主链路放这里。** 两个硬伤：

- 免费层是「Serverless Function」模型，冷启动给跳转链路加了不可控延迟，
  而短链跳转是要直出 HTML 的首跳；
- Hono 的 `nodejs_compat` 用法和 `[assets].run_worker_first` 的语义都没有对应物，
  得把「静态资源优先于 slug」这套路由规则重写一遍。

如果只是想要个备份域名，可以让它承担**后台页面 + 开放接口**，跳转还是留在边缘。

### D. 纯 Node VPS / 家用 NAS / 树莓派（改动量大，但最自由）

好处是 SQLite 文件、本地磁盘当对象存储、`node-cron` 当定时任务，全部零成本；
坏处是「免费」变成了「你有台机器」。需要：

1. `env.DB` → `node:sqlite`（**测试里已经是这套壳了**，等于现成的参考实现）或 `better-sqlite3`；
2. `env.MEDIA` → 本地目录 + `@fastify/static`；
3. `env.ASSETS` → 静态托管；
4. 入口从 `export default { fetch, scheduled }` 换成 `node:http` 或 Hono 的 Node adapter。

### E. Python / Go 系（Cloudflare Python Workers、Deta、Fly.io 免费额度等）

**也不建议。** 迁移不只是换运行时，是把 7200 行 JS 服务端逻辑 + 十几张表的迁移脚本
整体重写一遍，收益（省下的那点免费额度）完全不覆盖成本。

## 三、如果真要动手：可移植性改造清单

按「先做收益大、风险小」的顺序：

1. **写一个数据层适配器**（收益最大）。
   在 `env.DB` 位置上收一层，形状对齐 `test/helpers.js` 里那个壳：
   `prepare().bind().first()/all()/run()` + `batch()`。193 处业务代码不用动，
   换库只改这一个文件。顺便把 `RETURNING` / `ON CONFLICT` 的兼容点在壳里挡住。
2. **抽掉 KV 绑定**。既然没人读，`wrangler.toml` 里删掉即可，
   本地开发和文档一并简化 —— 这一步不用等移植。
3. **把 `CF-IPCountry` 收敛成函数**，比如 `lib/geo.js` 的 `countryOf(request)`，
   平台之间差异（`x-vercel-ip-country`、`cf-ipcountry`、无）都收在这一个函数里。
4. **邮件通知的 endpoint 已经可配，补文档**：在 `docs/NOTIFY.md` 里说明
   换平台时怎么指到 Resend / 自建 SMTP 网关。
5. **入口分层**：`src/index.js` 现在同时导出 `fetch` 和 `scheduled`。
   把 `scheduled` 抽成独立的 `src/handlers/inspect.js`，非 Workers 平台挂个 HTTP 路由调它即可。
6. **迁移脚本不需要动**：全 SQLite 语法，`node:sqlite` 与 libSQL 都能原样执行。

第 1 步做完，A / B / D 三条路的成本都会明显下降 —— 这也是唯一一步「现在做、以后省事」的改造。
第 2、3、5 步很轻，且**与移植无关也值得做**：它们消掉的是纯粹的噪音。

## 四、一句话总结

dwz 的 90% 是标准 Web 代码（Hono + 原生 DOM + SQLite 语法），
卡住移植的 10% 集中在数据访问层那 193 个调用点。
**不抽象这一层，就只能整仓库 fork 出去改；抽象了，换手就是换一个百来行的适配器。**
但就本项目而言，Cloudflare 免费额度已经是同类里最松的，
移植的真实收益更多在「多一个备份部署位」，而不是「省钱」。
