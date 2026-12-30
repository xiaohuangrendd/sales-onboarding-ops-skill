# 多渠道分发与首单执行方案

版本：1.0
适用商品：销售新人Onboarding一键部署｜钉钉多维表格建模与任务闭环

## 1. 唯一主路径

采用“一个交易入口 + 三个自然曝光入口 + 一个精准转化入口”的组合：

```text
支付宝 SkillPay
  └─ 唯一收款、订阅权益和商品交付入口
GitHub
  └─ 唯一公开源码/版本可信来源
SkillHub 普通 Skill
  └─ 中文 Skill 搜索和安装曝光，不承诺收费
skills.sh / npx skills
  └─ Agent 开发者检索和安装曝光，不承诺收费
Claude 自建 Marketplace
  └─ Claude 用户可按名称安装，不承载 Skill 单品支付
小红书/HR-销售运营社群
  └─ 场景内容引流，最终回到 SkillPay 商品页
```

不要同时把同一份完整付费包上传到多个公开目录。公开目录会使文件可下载或可复制，可能削弱订阅商品的交付控制。公开曝光版本与 SkillPay 交付版本必须明确区分：

- 公开版：方法论摘要、能力边界、合成案例、安装说明、演示数据；
- 付费版：完整模板、部署合同、验收清单和订阅权益；
- 任何公开版本都不得包含企业私有数据、真实人员、内部 ID、凭证、截图或私有链接。

## 2. 渠道判定

| 渠道 | 结论 | 用法 | 不能声称 |
|---|---|---|---|
| 支付宝 SkillPay | 保留为唯一交易入口 | 商品页、订阅、交付、退款 | 不能声称已有订单或自动成交 |
| SkillHub 普通 Skill | 可做中文曝光 | 发布脱敏免费版，标题和描述引导至商品说明 | 普通 Skill 不等于付费 Pay Skill |
| SkillHub Pay Skill | 暂不作为当前首发路径 | 只有把能力改造成后端服务、完成支付链路和平台审核后再评估 | 不能把当前文件包直接称为 Pay Skill |
| GitHub | 必做 | 公开展示版、版本记录、README、Issues | GitHub 不提供原生 Skill 收款 |
| skills.sh / npx skills | 做曝光，不做收费 | 规范仓库布局，使用真实安装触发检索；不刷量 | 不能保证收录或排名 |
| Claude 自建 Marketplace | 可做补充曝光 | `.claude-plugin/marketplace.json` + GitHub 仓库 | 自建市场不提供平台支付和自动曝光 |
| 钉钉 AI 助理市场 | 暂不作为首发 | 需要按产品方案商和 AI 助理市场规则申请 | 不能把公开 Skill 直接等同于已入驻钉钉市场 |
| 小红书/社群 | 做人工内容引流 | 真实案例、流程拆解、验收清单、购买入口 | 未经用户确认不得自动发帖、群发或投放 |

## 3. 渠道专用定位

### 3.1 GitHub

仓库建议名：`sales-onboarding-ops-skill`

首屏标题：

> Sales Onboarding Ops Skill｜Task loop, reminders, submissions, writeback, and DingTalk AI Table deployment

中文副标题：

> 把销售新人 Onboarding 从“培训计划”变成可推送、可催办、可回传、可写回、可推进的任务闭环。

README 必须包含：

1. 能力边界；
2. 脱敏声明；
3. 安装方式；
4. 钉钉授权和 dry-run 要求；
5. 不包含真实连接器和凭证；
6. SkillPay 购买入口；
7. 版本和变更记录；
8. 问题反馈方式。

### 3.2 SkillHub 普通 Skill

根据 SkillHub 官方教程，发布前需要实名认证，使用唯一 slug、版本、展示名、简介和许可证等元数据，并经过审核。当前适合发布“公开演示版”而非完整付费交付包。

建议展示名：

> 销售新人 Onboarding 任务闭环设计器

建议简介：

> 设计销售新人 Onboarding 的任务生成、推送、催办、处理人回传、证据校验、状态写回和下一节点推进规则；支持钉钉 AI 多维表格适配，但正式部署需要客户授权连接器并先通过 dry-run。

详情页首段加：

> 这是公开方法论与演示版。完整一键部署模板、验收清单和订阅权益以商品页为准；不要在未授权的企业环境中执行写入或发送操作。

### 3.3 skills.sh / npx skills

使用 GitHub 作为唯一源仓库，采用标准 `skills/<skill-name>/SKILL.md` 布局。不要通过重复安装刷量；只通过真实用户安装和真实使用获得自然检索机会。

建议 skill 名：

```text
sales-onboarding-ops
```

高意图关键词：

```text
sales onboarding, new hire onboarding, task workflow, reminders, completion collection, writeback, DingTalk AI Table, onboarding automation
```

### 3.4 Claude 自建 Marketplace

在公开 GitHub 仓库中加入 `.claude-plugin/marketplace.json`，并提供安装命令：

```bash
claude plugin marketplace add <OWNER>/<REPO>
claude plugin install sales-onboarding-ops@<MARKETPLACE_NAME>
```

该入口只承担发现和安装，不把它描述为支付渠道。购买、订阅、交付和退款仍回到 SkillPay。

### 3.5 内容与社群

只做人工发布，不自动群发。第一批内容固定为三个主题：

1. 《新人 Onboarding 为什么总卡在“有人发任务、没人回传”》；
2. 《把新人培训表改成任务闭环：推送、催办、回传、写回四个关键点》；
3. 《钉钉多维表格一键部署前，必须做的 10 项 dry-run 验收》。

每篇内容只保留一个 CTA：

> 查看商品说明并购买：支付宝 SkillPay 商品「销售新人Onboarding一键部署｜钉钉多维表格建模与任务闭环」。

不要使用“保证一天上线”“无需授权自动建表”“已服务大量企业”“已有销量”等未经证实表述。

## 4. 首单转化漏斗

```text
搜索关键词命中
→ 阅读场景文章或 GitHub README
→ 查看合成 dry-run 示例
→ 进入 SkillPay 商品页
→ 核对订阅价格、部署范围和权限
→ 买家本人完成购买/授权
→ 预览钉钉表结构和副作用
→ 创建测试新人
→ dry-run 验收
→ 客户确认后开启正式通知
```

首单优化只改三个地方：

- README 首屏先讲“处理人任务闭环”，不先讲“培训计划”；
- 商品页首屏明确“授权后预览，一键部署，先 dry-run，后正式通知”；
- 购买后第一步固定为“连接器权限检查 + 预览”，不要直接写入客户生产表。

## 5. 发布前硬门槛

### 已具备

- 公开 Skill 已脱敏；
- 有通用方法论、工具契约和企业适配模板；
- 有处理人回传、证据校验、写回和下一节点推进规范；
- 有钉钉一键部署预览、幂等、回滚和验收合同；
- SkillPay 商品已处于销售状态，价格为订阅制 ¥29.90/月，以当前页面和协议为准。

### 尚未证实，不能对外声称已完成

- SkillPay 之外任何渠道已正式收录；
- 已进入任何榜单或获得自然流量；
- 已有真实买家、订单或成交；
- 已在真实客户钉钉租户完成端到端部署；
- 钉钉 AI 助理市场已入驻；
- SkillHub Pay Skill 已开通；
- 任何平台保证排名、曝光或首单。

## 6. 执行顺序

1. 先建立 GitHub 公开展示仓库；
2. 从展示仓库生成 SkillHub 普通 Skill 版；
3. 配置 skills.sh 兼容目录和 Claude 自建 Marketplace；
4. 发布三篇场景内容，并统一指向 SkillPay；
5. 记录每个渠道的访问、安装、商品页点击和购买结果；
6. 收到真实买家后，只在买家本人确认授权后进行钉钉预览、dry-run 和正式部署；
7. 完成首个真实客户验收后，再决定是否申请钉钉 AI 助理市场或 SkillHub Pay Skill。

## 7. 证据标记规则

对外运营表使用以下状态：

- `planned`：已规划，未提交；
- `submitted`：已提交平台，等待审核；
- `approved`：平台明确显示通过；
- `public`：公开页面可被非登录用户访问；
- `installed`：有真实安装证据；
- `paid`：有订单和支付记录；
- `deployed`：有客户授权、部署日志和验收报告。

页面截图、口头提示或本地文件存在，都不能替代平台状态、订单记录或真实部署证据。
