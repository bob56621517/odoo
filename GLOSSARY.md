# Odoo

本仓库是 Odoo 20 的自维护分支；以下术语用于区分“记录的身份”和“记录之间的引用”。

## Language

**记录 ID（Record ID）**:
模型的数据库主键 `id`，用于唯一标识一条记录。
_Avoid_: 业务编号、主键编号

**ID 引用（ID reference）**:
任何保存记录 ID 的列或字段，包括外键列、`Many2oneReference` 和 `res_id` 这类不建外键的整数字段。
_Avoid_: 外键（只指数据库强制的外键约束）

**ID 序列（ID sequence）**:
由 `id` 列的 `bigserial` / `serial` 自动拥有、为新增记录生成主键的 PostgreSQL 序列；不包含业务用的 `ir.sequence` 数字。
_Avoid_: 业务序列、单号序列
