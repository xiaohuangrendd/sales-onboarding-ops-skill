# Sales Onboarding Ops Skill

把销售新人 Onboarding 从“培训计划”变成可执行、可追踪、可回传、可催办、可写回、可推进的任务闭环。

> Public, vendor-neutral, privacy-safe. No real company data, private IDs, credentials, or internal workflow definitions are included.

## 适合谁

- HR / People Ops
- Sales Enablement
- 销售主管和带教负责人
- 需要把新人培训任务接入钉钉 AI 多维表格的团队

## 它解决什么问题

很多新人培训不是没有内容，而是缺少执行闭环：任务发出后没人确认，逾期没人催，回传没有证据，结果没有写回，下一节点无法推进。

本 Skill 把这些环节建模为一条可验收的工作流：

```text
新人建档
→ 角色映射
→ 任务生成
→ 任务推送
→ 自动提醒/催办
→ 处理人回传
→ 身份与证据校验
→ 状态写回
→ 复核/下一节点推进
→ 审计与复盘
```

## 核心能力

- 任务时间轴和节点定义
- 负责人、处理人和角色映射
- 推送、补推、催办和升级
- 处理人表单/事件回传
- 必填字段、身份和完成证据校验
- 幂等键和防重复发送
- 状态写回和下一节点推进
- 三轮审计：文档、配置、运行
- 钉钉 AI 多维表格预览、一键部署合同和 dry-run 验收

## 钉钉部署边界

授权钉钉连接器后，Skill 可以先预览目标表结构、字段、视图、自动化和副作用，再由客户明确确认部署。正式通知前必须创建测试新人并完成 dry-run。

没有授权连接器、收件人无法唯一解析、权限不足或 schema 冲突时，停留在预览模式；不会猜测收件人、不会绕过授权、不会声称部署成功。

## 购买完整部署版

如果你需要完整的钉钉 AI 多维表格一键部署、任务自动生成、推送、催办、处理人回传、证据校验、状态写回和 dry-run 验收，请通过 SkillPay 购买：

[购买销售新人 Onboarding 一键部署版](https://skillpay.alipay.com/shelf/product?productId=P0806000219894775&merchantId=2088502782006455)

购买后流程：

1. 买家本人完成 SkillPay 登录和支付确认；
2. 安装并启用 Skill；
3. 授权自己的钉钉 AI 多维表格连接器；
4. 预览表结构、字段、视图和自动化副作用；
5. 创建测试新人并执行 dry-run；
6. 验收通过后，由买家本人确认开启正式通知。

价格、订阅周期、交付范围和退款规则以 SkillPay 当前商品页与协议为准。


## 快速开始

1. 阅读 `SKILL.md`，选择 Design、Adapt 或 Audit 模式。
2. 使用 `templates/enterprise-adapter.yaml` 填写私有适配配置，不要提交真实凭证或内部 ID。
3. 如接入钉钉，先使用 `templates/dingtalk-aitable-adapter.yaml` 生成预览。
4. 运行 dry-run，确认任务生成、收件人、回传、写回和下一节点推进。
5. 通过验收后，再由客户本人确认开启正式通知。

## 安全与隐私

- 不包含真实公司、员工、手机号、邮箱、userId、tenantId、tableId、workflowId、内部 URL、Token 或私有截图。
- 不在未经明确确认的情况下发送消息、写入记录或运行工作流。
- 不把“未找到证据”表述成“绝不存在”。
- 客户数据归客户所有，企业适配配置应放在私有文件中。

## 目录

- `SKILL.md`：Skill 主说明和工具契约
- `templates/`：通用流程、角色、任务和钉钉适配模板
- `references/`：回传闭环、30 天产品和钉钉部署合同
- `checks/`：三轮审计、隐私和部署验收清单
- `examples/`：合成新人和合成审计报告
- `marketplace/`：商品描述、定价、发布检查和多渠道分发计划

## GitHub 运营

立即执行清单见 `marketplace/github-launch-checklist.md`。GitHub 负责公开发现、版本可信度和使用讨论；SkillPay 负责真实购买、订阅和交付。

请使用 GitHub Issues 提交可复现的问题，使用 Discussions 讨论接入方式、任务模型和功能建议。不要提交任何企业私有数据、访问凭证或真实客户记录。

## License

MIT。详见 `LICENSE`。
