# GLOWS.AI project skills

- **geo-monthly-client-update** — 根据本项目的GEO月报、基线和约定指标，核对数据并起草客户发送话术、会议讲稿及相关追问答法。入口：[SKILL.md](.agents/skills/geo-monthly-client-update/SKILL.md)。

用户调用 `$geo-monthly-client-update`，或要求使用GEO月报客户沟通流程时，先读取该SKILL.md及按需引用的模板文件。

执行时只使用GLOWS.AI当前提供的月报、基线、事实资料及双方确认的统计口径。缺少关键数据时明确指出，不沿用其他客户的数字、合同目标或历史日期。

这是一项项目级skill，只起草和核对内容，不自动联系客户或发送消息。后续指令如有更新，以用户最新要求为准。
