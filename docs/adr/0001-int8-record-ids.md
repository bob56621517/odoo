---
status: accepted
---

# 新数据库的记录 ID 与引用统一使用 int8

> 跟踪议题：[shixy/odoo#7](https://onedev.sxyz.top/shixy/odoo/~issues/7)。
> 范围拆分、P0–P3 分层和上游同步取舍见 [bigint-id-scope.md](../bigint-id-scope.md)。

## 背景

Odoo 20 默认用 PostgreSQL `int4` 存记录 ID：建表写死 `id SERIAL`（`odoo/tools/sql.py`），`base` 的初始化 SQL 也是 `serial` / `integer`；`Id`、`Many2one`、`Many2oneReference` 的列类型都是 `('int4', 'int4')`，`Many2many` 关系表的手写 DDL 也写死 `INTEGER`。`Id.update_db()` 本身是空实现，所以 Odoo 不会主动把已有的 `id` 改回 `int4`；容易被 ORM 改回或重新建成 `int4` 的是 `Many2one` / 依赖字段声明的整数字段，以及新建表、恢复旧库等路径。

本分支直接维护 Odoo 源码并自行部署，只面向**新建数据库**：创建表、外键、关系表与 ID 序列时，记录 ID 及其引用一律使用 64 位。已有的 `int4` 数据库不做迁移，需要重新建库。

## 决策

**范围：新库中一整套 int8，而不是只改主键列。**

- 所有普通表的 `id` 主键列在创建时使用 `bigserial`。
- 所有引用记录 ID 的列在创建时使用 `bigint`：数据库外键（`Many2one`、`Many2many` 关系表、手写 DDL 的外键）、`Many2oneReference`，以及不建外键但语义上存记录 ID 的整数字段（`res_id`、`ir.actions.act_window.res_id`、`mail.alias` 的 thread ID、`res.device.log.user_id` 等）。
- 所有 `id` 列所属的序列（`<table>_id_seq`）为 `bigint`。
- 不把普通 `Integer` 字段（计数、颜色、业务 `ir.sequence` 数字等）全局改成 `int8`；非外键的 ID 引用通过独立的 64 位字段类型 `BigInteger` 声明。

**代码声明与建表路径必须一起改。**

- `Id`、`Many2one`、`Many2oneReference` 的列类型为 `int8`；普通 `Integer` 保持 `int4`。
- `create_model_table` 使用 `BIGSERIAL`；`Many2many` 关系表、`base_data.sql`、`res.users.apikeys`、`l10n_ae_ubl_pint` 关系表等手写 DDL 使用 `BIGINT` / `BIGSERIAL`。
- 普通 `Integer` 字段如果实际存放记录 ID，改用 `BigInteger`。
- `id`、关系 ID 和普通整数读出时保持 Python `int`；是否转为 wire 类型由 RPC 层决定，不在字段层丢失精度。

**外围同步升级，但不改变协议类型。**

- XML-RPC：响应层把超过 2^31 的整数统一编码为 double，避免 `OverflowError`；入站 double 形式的整数 ID 由 `Many2one` / x2many 转换回 `int`，`read`、`search`、`create`、`write` 和 M2M 命令均可往返。double 精确到 2^53-1。
- Web / JSON：继续使用 JSON number；JavaScript 安全整数上限为 2^53-1。前端 `parseInteger` 放宽到安全整数范围，`ir.default` 对 `BigInteger` 使用 64 位校验。
- 生产代码中把记录 ID 强转 `::int4` / `::int` 的位置改为 `::int8` / `::bigint`，包括 company-dependent `many2one` 的 JSON 删除、递延凭证复制、properties / analytic / parent_path 等 ID 解析。
- `account_bank_statement_line.internal_index` 中嵌入 `id` 的定宽从 10 位扩到 19 位，避免记录 ID 超过 10 位后排序错乱。

**明确不做。**

- 不迁移已有 `int4` 数据库，不提供升级脚本，也不要求在旧库上执行 `ALTER`。
- 不为前端或 XML-RPC 引入字符串 ID / `BigInt` 协议；数据库与 ORM 支持到 `int8`，但 RPC/Web 的精确表示上限为 2^53-1。超过该范围需要另行设计 ID 的字符串化协议，不在本次范围。

## 后果

- `id` 及 ID 引用列每条值多占 4 字节；普通 `Integer` 列不受影响。
- 旧库必须重建；本分支不保证在旧 `int4` 库上的行为。
- 自定义模块如果直接用 `Integer` 存记录 ID，需要改用 `BigInteger`；本次不修改第三方模块的声明。
- 超过 2^31 后，XML-RPC 返回的整数是 double；2^31 到 2^53-1 之间数值精确，超过 2^53-1 会失真。Python / ORM 内部仍是无损的 Python int。
- 新建库的 `base_data.sql` 初始化、模块安装、`Many2many` 建表、`res.users.apikeys` 建表都会直接得到 64 位结构；这是本次唯一验收路径。
