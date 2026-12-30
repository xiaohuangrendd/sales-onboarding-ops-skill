# GitHub 首发操作清单

仓库名称建议：`sales-onboarding-ops-skill`

## 发布前

- [ ] 复制 `universal-sales-onboarding-ops/` 到 GitHub 新仓库
- [ ] 仓库先保持 Private
- [ ] 检查没有 `.env`、Token、私钥、真实企业数据或内部链接
- [ ] 设置 `main` 分支保护
- [ ] 开启 Issues 和 Discussions
- [ ] 设置三个 Discussions 分类：公告、使用问答、功能想法
- [ ] 设置 About Description 和 Topics
- [ ] 上传 1280×640、1 MB 以下的 Social Preview 图片
- [ ] 创建 `v0.1.0` Release，附变更说明和脱敏 ZIP
- [ ] 人工打开 README、SKILL.md、商品入口，检查链接和文案

## About Description

```text
Sales onboarding task-loop skill: reminders, submissions, evidence checks, writeback, next-node progression, and DingTalk AI Table deployment previews.
```

## Topics

```text
sales-onboarding onboarding-automation sales-enablement people-ops hr-automation task-workflow workflow-automation reminders completion-collection writeback idempotency ai-skill agent-workflow dingtalk ai-table onboarding-ops
```

## 首发公告

标题：

```text
Sales Onboarding Ops Skill v0.1.0：从培训计划到任务闭环
```

正文：

```text
本项目把销售新人 Onboarding 建模为可推送、可催办、可回传、可校验、可写回、可推进的任务闭环。

适合 HR、People Ops、Sales Enablement 和带教负责人。公开仓库包含脱敏方法论、模板和合成案例；真实企业部署需要客户授权连接器、预览、dry-run 和明确确认。

完整钉钉一键部署交付以 SkillPay 商品页为准：
销售新人Onboarding一键部署｜钉钉多维表格建模与任务闭环

请不要在 Issues 或 Discussions 中提交真实员工数据、企业 ID、凭证或私有链接。
```

## 首周内容节奏

- Day 1：README 首发 + v0.1.0 Release + 公告
- Day 2：发布“为什么培训计划无法形成执行闭环”讨论帖
- Day 3：发布合成 dry-run 示例，解释推送、回传和写回
- Day 4：发布“如何防止重复推送”的设计说明
- Day 5：发布“钉钉部署前 10 项验收”说明
- Day 6：整理 FAQ，回答已出现的使用问题
- Day 7：查看 Insights → Traffic，记录 views、unique visitors、clones、referrers 和热门路径

## 每周指标记录

GitHub Traffic 只保留最近 14 天。每周固定记录：

- README views
- unique visitors
- clones / unique cloners
- top referrers
- top paths
- Release 页面访问
- Discussions 新增问题
- SkillPay 商品页访问
- SkillPay 订单数

GitHub 访问量不等于购买量。只有 SkillPay 订单记录才标记为 `paid`。

## 转化规则

- README 首屏只保留一个购买 CTA。
- 不承诺榜单、排名、销量或首单日期。
- 不使用“无需授权自动建表”等夸大表述。
- 买家购买后，先做权限检查和部署预览，再做测试新人 dry-run。
- 真实通知和生产写入必须由买家本人确认。
