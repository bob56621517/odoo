# 新库 int8 改造：范围拆分与上游同步讨论

这是对 [ADR-0001](adr/0001-int8-record-ids.md) 的补充说明。本说明最初写于“一个提交装下全部改动”的阶段；该提交现已按 `Layer: P0`–`P3` 拆成多个提交，跟踪议题见 [shixy/odoo#7](https://onedev.sxyz.top/shixy/odoo/~issues/7)。范围明显大于“只让新库的 id/序列/外键是 int8”的最低要求；也大于一个便于持续同步上游的 Odoo fork 应长期背在主线上的补丁。

## 只改 `Id.column_type` 为什么不够

`Id` 只是 ORM 的类型声明；新建库还有几条绕过它的路径：

- `odoo/tools/sql.py` 的 `create_model_table` 写死 `id SERIAL`；
- `odoo/addons/base/data/base_data.sql` 启动表写死 `serial` / `integer`；
- `Many2one`、`Many2many` 的关系列、`Many2oneReference` 各自写死了 `int4` / `INTEGER`；
- `SERIAL` 对应的是 `AS integer` 序列，只改列类型后序列仍会在 2^31 处耗尽；
- `res.users.apikeys`、`l10n_ae_ubl_pint` 关系表、两处 `create_column(..., 'int4')` 完全绕开 ORM。

因此“让新库 id、序列、外键都是 int8”最少也要改到这组核心声明；但 **P2 以后** 不是“让类型是 int8”所必需的，而是“真的出现大于 2^31 的 ID 时，所有外围代码都不炸”的深度兼容。

## 改动构成（P0–P3）

| 层 | 文件数 | 内容 | 是否最低要求 | 上游冲突面 |
|---|---:|---|---|---|
| P0 核心声明 | 14 | `Id`、`Many2one`、`Many2oneReference`、M2M、`BIGSERIAL`、`base_data.sql`、手写 DDL、signaling 表；以及随之必须更新的 4 个 test_base 测试 | 是 | 核心文件，无法避免；但文件少、改动集中 |
| P1 RPC/Web 外围 | 4 | XML-RPC 大整数编解码、Web `parseInteger` 安全整数范围及对应测试 | 否，只服务“真实超过 2^31 的 ID” | `rpc`、`web` 两个模块；`web` 改动较易冲突 |
| P2 非外键 ID 字段 | 25 | `BigInteger` 字段类型、`ir.default` 64 位校验、22 个文件里的 24 个 `fields.Integer` 记录 ID 字段改 `BigInteger` | 否，只服务这些字段中有大于 2^31 的 ID | **高**：散落在 base/mail/sms/portal/purchase/web 等 22 个文件 |
| P3 弱类型 ID 转换 | 16 | account/project/hr/website/analytic 等的 `::int` → `::bigint`、`internal_index` 宽度 | 否，只服务这些功能中有大于 2^31 的 ID | **高**：散落在 account/project/website 等模块 |
| 已提交文档 | 2 | ADR、GLOSSARY | — | — |

文件数有重叠（如 `base_partner_merge.py` 既在 P2 也在 P3，按 P2 计），代码/测试合计 59 个文件；本说明另计。

## P2/P3 具体会怎么坏

以 `id = 2147483648`（2^31）为例。P0/P1 之后，普通 ORM 创建该记录、用 `Many2one`/`Many2many` 关联、通过 RPC 读写都没问题；下面两类地方仍然按 int32 处理。

### P2：存 ID 但没被当作外键的 `Integer` 字段

这类字段不是 `Many2one`，所以 P0 不会改它；列还是 `int4`，往里面写大于 2^31 的 ID 时 PostgreSQL 直接报 `integer out of range`。

- `ir.actions.act_window.res_id`：智能动作指向的记录 ID。目标记录 ID 为 2147483648 时，保存动作失败，动作打不开。
- `portal.share.res_id` / `payment.link.wizard.res_id` / `sms.composer.res_id` / `snailmail.letter.res_id`：分享、付款链接、短信、 snailmail 指向的记录 ID 超过 2^31 时，创建导向失败。
- `mail.alias.alias_force_thread_id` / `alias_parent_thread_id`：邮件别名绑定的记录 ID 超过 2^31 时，别名配置存不下。
- `sms.mail.notification.sms_id_int` / `mailing.trace.sms_id_int` / `mail_mail_id_int`：这些字段故意不建外键（源记录可单独删除），但仍是 `Integer`；源记录 ID 超过 2^31 后，插入或统计链接会失败。
- `ir.logging.create_uid` / `write_uid`、`res.device.log.user_id`、`res.users.deletion.user_id_int`：用户 ID 或审计引用超过 2^31 时溢出；用户 ID 通常没这么大，所以优先级低，但同属一类。
- `ir.filters.embedded_parent_res_id`、`ir.embedded.actions.parent_res_id`、`base.partner.merge.line.min_id`、`hr.expense.former_sheet_id`、`event.lead.request.processed_registration_id`、`chatbot.message.user_raw_script_answer_id` 等：各自功能遇到大 ID 时会报同样的错误。

这类问题只在对应功能真的使用大于 2^31 的 ID 时出现；ID 都小于 2^31 时，P2 完全不触发。

### P3：代码里把 ID 当 int32 解析的 SQL / JSON

P3 不改列类型，改的是代码中的 `::int`、`::int4` 和字符串/JSON 解析。即使列已经是 `bigint`，SQL 里的 `2147483648::int` 仍会报 `value "2147483648" is out of range for type integer`；有些地方还会静默排错序。

- `account.account.parent_path` 把祖先 ID 存成 `"1/2/3/"` 字符串；查询时 `ancestor.id = t.id::int`。父科目 ID 为 2147483648 时，创建子科目、查科目完整名称、按 parent_path 搜索都会报 int 越界。
- company-dependent `Many2one` 的值存在 JSONB 中；删除记录时要 `value::int4 IN (...)` 清理引用。删除 ID 为 2147483648 的记录时，这一步把 JSON 里的 ID 转 int4，报越界。
- `ir.properties` / `Properties` 的多对一字段查询用 `%(property)s::int IN (...)`；属性值指向的记录 ID 超过 2^31 时，按属性搜索报错。
- `analytic_distribution` 的 JSON key 是 analytic account ID；分组统计里 `regexp_matches(...)[1]::int` 会在大 ID 时越界。
- `project` 的 `duration_tracking` JSON 里 key 是 stage ID，报表 join 用 `step.stage_id::int`。
- `account.move` 复制递延凭证时把 `move.id` / `auto_post_origin_id.id` 显式转 `::int4`；`account.move` 自身 ID 超过 2^31 后，生成下一期凭证失败。
- `account_bank_statement_line.internal_index` 把 ID 以 10 位定宽拼进字符串；这里不是 2^31 限制，而是超过 9,999,999,999 后字符串排序会错（静默错误）。
- 其余如 website 父路径、res_currency/partner 的 root company ID、cloud storage 的 min attachment ID、hr leave 报表的 ID 列，都是同一类“ID 被当 int32 解析”。

没有大于 2^31 的 ID 进入这些功能时，P3 也不会触发。

### 为什么需要这么多文件

Odoo 没有一个统一的“记录 ID 整型”转换层：`Integer` 同时用于计数、颜色、业务序号和 ID 引用；`::int` 分散在各 addon 的 SQL 里。想只修 ID 语义，就只能逐个字段/逐个调用点改，于是 P2/P3 文件散、冲突面大。

另一种写法是把全局 `Integer` 直接改成 `int8`，只需改一个声明，但会把约 600+ 个非 ID 整数字段一起放宽，并破坏 `account_bank_statement_line` 里 `sequence` 必须为 int4 的断言等假设；那比当前方案更宽，不是更小。

## 我对范围的误判

你最开始说的是“新库 id/序列/外键 int8，外围跟着升级，例如 RPC”。我把“外围跟着升级”执行成了“把所有可能受 >2^31 影响的代码都补上”，并直接做完、提交，没有先把 P2/P3 这两层摊开给你选。
按 fork 姿态，合理拆法应是：

1. **P0 必做**：让新库的类型、序列、外键、`Many2oneReference` 正确；
2. **P1 看是否需要**：现在/近期是否会有真实大于 2^31 的 ID 通过 RPC/Web 读写；
3. **P2/P3 单独决策**：只有确认会用到那些功能（动作 `res_id`、mail/sms 链接、`ir.logging`、account 报表/父路径等），才把对应补丁背在 fork 上。

## 两种可行的 fork 取舍

### A. 最小 fork（推荐，如果近期不会超过 2^31）

保留 P0 + P1，约 18 个文件（含 4 个核心测试、2 个 RPC/Web 测试）。P2/P3 不进主线，可作为独立分支或补丁保留。

- 新库：`id`、序列、外键、M2M、`Many2oneReference` 都是 int8；RPC/Web 对大于 2^31 的 ID 可用。
- 已知未覆盖：`ir.actions.act_window.res_id`、`mail.alias` 的 thread ID、`sms`/`portal`/`payment` 的 `res_id`、`ir.logging` 的 uid 等仍为 int4；`account`/`project`/`hr`/`website` 的部分 SQL 仍按 int 解析 ID。这些路径一旦遇到大于 2^31 的 ID 会自己出错。
- 上游同步：冲突集中在 `Id`/字段类型/建表/`base_data`/RPC；改动量可控。

### B. 完整 fork（如果确实要跑大 ID 业务）

保留 P0–P3，但把当前一个提交拆成 4 个提交（P0/P1/P2/P3 各一），文档单独提交。P2/P3 仍会带来高冲突面；每次同步上游要接受这部分维护成本。

- 全部 ID 语义字段、RPC/Web、account/project 等弱类型转换都按 int8 处理。
- 代价：约 60 个文件；上游 `addons/*` 与 `odoo/orm` 变更都可能撞车；P2/P3 多数是一行改动，但文件分散，冲突定位成本高。

## 上游同步上的建议

- **P0 是无法回避的**：`Id`、`Many2one`、M2M、建表、`base_data.sql` 都是上游也会动的文件，任何 fork 的 bigint 改动都无法零冲突；只能保持 diff 小、集中。
- **P2/P3 是主要冲突来源**：它们不改变“新库结构”，只是在调用点把 `int` 放宽；把它们单独放一个分支/补丁队列，等真的需要大 ID 时再叠加，能显著降低日常同步成本。
- **测试跟 P0 走**：`test_schema`、`test_search`、`test_properties`、`test_company_checks` 的期望必须随类型改；`rpc`/`web` 测试跟 P1 走。测试改动虽会冲突，但不应为了少冲突而让主线测试长期红灯。
- 当前分支未 push；已按 P0–P3 拆成多个 commit，不需要重做。

## 决定

2026-12-15：用户确认保留 P0–P3 全量，不撤回；当前代码提交保持不变。是否后续拆成多个提交，另行决定。
