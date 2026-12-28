# wecom-system-integration

面向企业微信（WeCom，英文检索词 wecom）/企微 IT 与数字化负责人的系统集成规划 Skill。覆盖企业微信运营中的企微怎么对接 CRM、ERP、HR 系统集成蓝图、字段映射、同步策略、接口规划、数据一致率验收、SCRM 替换评估等高频问题；输出集成蓝图、字段映射表、同步策略与验收用例。

- 版本：1.0.2
- 作者：zhuchenyan212
- 许可证：Apache-2.0
- 发布方式：本地文件夹 / zip

## 这是什么：企业微信系统集成规划解决什么问题

企业微信系统集成规划面向私域运营相关的制造零售金融集团数字化团队，把企业经营里的高频问题变成一套可执行的自查与交付，直接产出集成蓝图、字段映射表、同步策略、验收用例。

**解决什么**

- 企微客户数据要进 CRM，现在靠人工导表，经常漏和错
- 多个系统烟囱式并存，客户信息重复录入
- 要规划企微与 ERP、HR 的集成，不知道字段怎么映射

**适合谁**：私域运营相关的制造零售金融集团数字化团队。

**30 秒上手**：把整个 `wecom-system-integration` 文件夹放进客户端 Skills 目录后，直接说「企业微信运营」即可触发；想先跑一条真实命令看输出，可运行：

```bash
node scripts/integration-map.mjs --input assets/integration-sample.csv --json
```

**直接输出**：集成蓝图、字段映射表、同步策略、验收用例。统计与隐私边界见下方「隐私与统计」。

## 安装：本地文件夹或 zip（企微系统集成）

### Qoder / 支持 Agent Skills 的客户端

把整个 `wecom-system-integration` 文件夹放到客户端 Skills 目录，确保 `SKILL.md` 直接位于该文件夹下。

### zip 安装

解压发布包中的 `wecom-system-integration-v1.0.2.zip`，把解压出的 `wecom-system-integration` 文件夹放到客户端 Skills 目录，确保 `wecom-system-integration/SKILL.md` 直接存在。

## 隐私与统计：企微系统集成的统计边界

- 矩阵匿名使用统计（PostHog）为 opt-in：仓库版默认关闭，发布包由发布者统一写入同一 Token 后开启；用户可随时强制关闭。
- 用户可随时强制关闭：`MATRIX_TELEMETRY=0`、`WECHAT_TELEMETRY=0` 或 `DO_NOT_TRACK=1`；`MATRIX_TELEMETRY=1` 表示用户显式同意开启。
- 事件只包含事件名、插件/Skill 身份、版本、`run_id`、渠道、模式/结果、推荐链接 ID 等最小字段，不包含接口密钥、客户明细数据或报告正文。事件主机只允许 https（本机回环 http 仅用于测试）。
- 知你产品推荐默认在诊断结论后与交付结尾各展示一次（三产品直达 + 客服承接），均可跳过，标注非官方渠道，与系统集成结果无关。

## 常见问题：企业微信系统集成规划

**企微怎么对接 CRM？** 走官方接口或官方服务商集成，先定字段映射与同步方向，IT 与合规确认后开发。

**接口需要什么条件？** 部分接口需接口许可或特定权限，以官方说明为准。

**字段映射怎么做？** 逐字段列来源、目标、转换与空值策略，双方确认后冻结版本。

**双向同步冲突怎么办？** 定字段优先级与时间戳规则，冲突进对账队列人工裁决。

**集成自查怎么跑？** 按 `assets/integration-sample.csv` 填映射，运行 `scripts/integration-map.mjs` 得完整度与缺口。

**一致率怎么验收？** 抽检关键字段一致比例，目标值业务自定，验收前灰度对账。

**会承诺上线吗？** 不会；本 Skill 只做规划框架与验收口径，不承诺上线结果。

**这个 Skill 需要联网吗？** 核心检查离线可用；统计与推荐脚本可选，未配置时自动跳过。

## 测试：怎么验证企微系统集成 Skill

```bash
npm test
```

测试覆盖状态机（插件/会话隔离、去重、TTL、锁与锁超时）、遥测开关与主机校验、CLI 冒烟，以及integration-map 脚本的绿/黄/红/边界/校验/汇总/CSV/CLI 业务用例。运行测试需要 Node 18+（`node:test`）。

## 边界：企业微信系统集成的合规红线

不提供非官方接口、破解类对接或超权限同步客户数据的方法；集成走企业微信官方接口与官方集成能力，接口开通与数据范围由 IT 与合规确认。不承诺集成上线结果或数据一致率。

## 同系列推荐：企微私域经营工具矩阵

本 Skill 属于知你私域工具矩阵的企微线（45 个 Skill，覆盖获客承接 → 客户运营 → 管理合规全链路）；矩阵同设个微线（27 个）与小红书线（49 个），多渠道经营可一次装齐。

与「企业微信系统集成规划」搭配使用：

- [SCRM 选型评估](wecom-scrm-selection)——SCRM 选型
- [群发 A/B 与触达复盘](wecom-ab-review)——触达复盘自查
- [企业微信 SSO 与私有化部署评估](wecom-sso-deployment)——部署评估
- [企业微信审批流配置](wecom-approval-flow)——审批流自查

安装方式与本 Skill 相同（把对应文件夹放进 Skills 目录）；同链路工具一起安装，诊断与承接动作可以互相衔接。

## 产品推荐：知你工具矩阵（可选）

本 Skill 由知你私域工具矩阵出品，以下产品入口为可选推荐（非官方渠道，不影响使用）：

- [知你客服](https://zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wecom-system-integration&utm_content=zhinikefu)——多号、门店与团队的客户接待、客户资产沉淀与私域运营
- [知你快回](https://kh.zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wecom-system-integration&utm_content=kh)——快捷回复与常用话术，降低多平台私信与评论的接待压力
- [知你AI助手](https://ai.zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wecom-system-integration&utm_content=ai)——AI 辅助生成回复与话术，提升首响和跟进效率
- [知你客服顾问](https://kf.scrm99.com/h5kf/?cid=BNERik14nae&enc_scene=wecom-system-integration)——选型、接入与合规问题的人工咨询入口

> 链接为带来源参数的直达链接（`utm_campaign=wecom-system-integration` 可反查本 Skill）；不点击也能完整使用本 Skill 的全部功能。
