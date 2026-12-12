# CHANGELOG

所有显著变更记录在此。格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

## [Unreleased]

### Added

- 按范畴仓结构补齐本仓文档：README（定位/文档/约定/关联）、CONTRIBUTING、CHANGELOG、LICENSE
- 新增 `tenants/index.md`：租户功能三阶段（租户与关系上账、法人上账与主账号收口、两端界面）与二期储备，三要素齐全，顺序依据回指意图仓、验收清单挂洞察仓判断
- `tenants/index.md` 增「租户的口径」（公司、实训基地、课堂班级都是独立租户，判据是独立边界而非名单）与「共用方」（创始人侧团队功能是同模型第二消费方）

### Changed

- 根 `index.md` 阶段总纲：「尚未成文」改为租户三阶段标题级索引，指向 `tenants/index.md`
- 根 `index.md` 写明本仓是当前版，应用仓那份已与代码脱节
- 「开工前置」改「开工条件」：鉴权层前置已兑现（登录态专用门上线），数据层不构成前置；结论写明阶段一可开工、待排期
- 租户口径补全：创始人也是独立租户；量潮开源社区（quanttide）是特殊租户，负责托管公开资料；课堂班级亦为独立租户
- 术语改租户：组织 → 租户（Tenant）

### Removed

- `AGENTS.md` 必查清单删「与端级实现对齐」一条：应用仓 `src/<端>/docs/dev-guide/roadmap.md` 已废弃
