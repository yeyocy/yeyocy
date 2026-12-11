# 李成业（yeyocy）· AI 产品 & 法律科技工程作品集总览

> **2027 届法学本科｜AI 产品经理 / AI 策略运营 / Agent 评测方向**  
> 🌐 **在线交互作品集（免登录直达）**：**[https://yeyocy.github.io](https://yeyocy.github.io)**  
> 📦 **全量项目代码库**：[ContractAgent v4 桌面端](https://github.com/yeyocy/ContractAgent) ｜ [14 个可运行工程合集](https://github.com/yeyocy/yeyocy.github.io)

我的核心方法论不是「套壳做聊天框」，而是**用工程与评测方法解决 AI 在真实业务与合规场景里最不可靠的环节**——钱不能算错、法条不能编、隐私不能裸奔、策略要能算账、多轮对话不能漂移。以下 **15 个独立项目（230+ 项自动化单测）** 均可直接在线体验或本地一条命令复现。

---

## 一、置顶推荐：5 个可直接体验的旗舰作品

### ★ 旗舰桌面端｜[ContractAgent v4 · 企业合同智能审查台](https://github.com/yeyocy/ContractAgent)
- **解决痛点**：法务/业务想用大模型审合同，但企业绝不允许把真实主体、金额、日期裸奔发上云。
- **核心设计**：`112 条本地确定性规则（校验 33 部法条，区分法定依据与实务惯例）` + **本机可逆假名脱敏上云**（主体替换 + 保比例金额缩放 + 日期平移 + 发送前左右对照确认，回传精准还原原文区间）。
- **可复现指标**：12 份离线基准集 **Exact F1 98.04%**（Precision 100% / Recall 96.15%，强负样本 4/4 零误报，诱饵拦截 7/7）、**38/38 单测通过**，已打包 **55.8 MB Windows 便携桌面版**（[Releases 下载](https://github.com/yeyocy/ContractAgent/releases)）。

### ▶ 11｜[破绽法庭（Courtroom Bluff）· AI 庭审博弈 & Agent 一致性评测场](https://yeyocy.github.io/11-courtroom-bluff/web/index.html)
- **在线秒玩（零登录 / 零 API Key）**：[点此 60 秒直接开庭](https://yeyocy.github.io/11-courtroom-bluff/web/index.html) ｜ [源码与 README](https://github.com/yeyocy/yeyocy.github.io/tree/main/11-courtroom-bluff)
- **核心创意**：打破普通聊天框，用 **「左栏物证手牌（含干扰项）+ 中栏证人心理防线与矛盾追问 + 拍桌出示击穿谎言 + 右栏自动生成 SVG 证言时间线红线」** 驱动 3 宗中国争议改编案件；右上角一键切换 **PM 评测上帝视角**，亦支持填任意 OpenAI 兼容 Key 实时飙戏。
- **实跑指标**（36 轨迹 / 216 轮）：人设漂移 `83.3% → 0.0%`、时间线矛盾 `91.7% → 0.0%`、提前剧透 `33.3% → 0.0%`、证据击穿响应 `25.0% → 100.0%`；**39/39 单测通过** + Python↔JS 35 步黄金轨迹对齐。

### ▶ 12｜[灰产攻防实验室（PolicyWar）· 风控策略红蓝对抗沙盒](https://yeyocy.github.io/12-policy-war/web/index.html)
- **在线秒玩（实时调参算账）**：[点此直接拖动策略滑块](https://yeyocy.github.io/12-policy-war/web/index.html) ｜ [源码与 README](https://github.com/yeyocy/yeyocy.github.io/tree/main/12-policy-war)
- **核心创意**：把「敏感词检测」升维成大厂风控/合规策略沙盒——左侧**红队 6 类灰产变异引擎**（谐音/拆字/Emoji/疗效隐喻/私域暗语/AI 软广），右侧**蓝队 4 旋钮** `0.40ms` 实时重算 120 条标注样本（60 灰产 + 60 易误杀好商家）的漏放、误杀、人审成本与净 GMV 帕累托前沿。
- **实跑指标**（网格搜索 3,864 组参数）：召回 `31.7% → 100.0%`（`+68.3pp`）、误杀 `61.7% → 1.7%`、净 GMV `-34.67 → +51.96 万/天`；**56/56 单测通过** + 2,928 项跨语言对齐。

### ▶ 13｜[OfferRadar · 27 届反画饼 JD 透视镜 & 投递转化实验室](https://yeyocy.github.io/13-offer-radar/web/index.html)
- **在线秒玩（4 大工具 Tab）**：[点此直接体验 JD 排雷与 AI 味诊断](https://yeyocy.github.io/13-offer-radar/web/index.html) ｜ [源码与 README](https://github.com/yeyocy/yeyocy.github.io/tree/main/13-offer-radar)
- **核心创意**：0 号用户 Dogfooding 闭环——内置 **18 类 JD 高危坑位排雷 + 10 项硬门槛抽取 + 5 维能力雷达 + 分岗简历选版推荐**、**AI 味浓度 0–100 诊断台**、**90 条脱敏实战投递 A/B 漏斗** 与 **120 条 27 届本科友好校招雷达**。
- **实跑指标**：40 条 JD 排雷召回 `100%`（Holdout 泛化 `80%`）、优质岗误报 `0%`；去 AI 味话术转化提升 `+28.9pp`（`p=0.007` 显著）；**37/37 单测通过**（内置全目录零 PII 隐私扫描）。

### ▶ 14｜[黄金 3 秒实验室（HookLab）· 短视频/短剧逐秒留存诊断与 AIGC 分镜 A/B 模拟器](https://yeyocy.github.io/14-hook-lab/web/index.html)
- **在线秒玩（4 大模块联动）**：[点此直接诊断脚本与生成分镜](https://yeyocy.github.io/14-hook-lab/web/index.html) ｜ [源码与 README](https://github.com/yeyocy/yeyocy.github.io/tree/main/14-hook-lab)
- **核心创意**：针对快手星芒/抖音/小红书前 3–8 秒生死线痛点——**0–30s SVG 逐秒留存 X 光片与红色断崖归因** + **4 种开篇结构 A/B 双曲线改装对比（含 10 万曝光有效 VV 与分账增量公式）** + **可灵/即梦中英文 AIGC 分镜 Prompt 一键导出**。
- **实跑指标**：60 条 5 垂类主集分类准确率 `91.7%`、Spearman ρ `0.828`、断崖归因 `94.4%`；12 条独立 Holdout 准确率 `91.7%`、ρ `0.911`；**44/44 单测通过** + 1,127 项 Python↔JS 跨语言对齐。

---

## 二、全部 15 个项目索引总表

| 编号 | 项目名称 | 方向 | 核心量化结果 | 直达入口 |
|---|---|---|---|---|
| **V4** | **ContractAgent 桌面版** | 法律科技 / 隐私脱敏 | 112 规则 / 33 法条 / F1 **98.04%** / 38 单测 | [GitHub](https://github.com/yeyocy/ContractAgent) · [桌面版](https://github.com/yeyocy/ContractAgent/releases) |
| **11** | **破绽法庭（Courtroom Bluff）** | C 端 AI 交互 / Agent 评测 | 3 案可通关 / 漂移·矛盾·剧透 **0%** / 39 单测 | [▶ 在线玩](https://yeyocy.github.io/11-courtroom-bluff/web/index.html) · [源码](https://github.com/yeyocy/yeyocy.github.io/tree/main/11-courtroom-bluff) |
| **12** | **灰产攻防实验室（PolicyWar）** | 平台治理 / 风控策略 | 召回 **+68.3pp** / 误杀 **1.7%** / 净 GMV **+52 万/天** / 56 单测 | [▶ 在线玩](https://yeyocy.github.io/12-policy-war/web/index.html) · [源码](https://github.com/yeyocy/yeyocy.github.io/tree/main/12-policy-war) |
| **13** | **OfferRadar** | AI 应用 / 增长漏斗 | 18 类排雷 / AI 味诊断 / A/B **p=0.007** / 37 单测 | [▶ 在线玩](https://yeyocy.github.io/13-offer-radar/web/index.html) · [源码](https://github.com/yeyocy/yeyocy.github.io/tree/main/13-offer-radar) |
| **14** | **黄金 3 秒实验室（HookLab）** | 内容增长 / AIGC 短剧分镜 | 留存诊断 **91.7%** / ρ **0.828** / 可灵分镜导出 / 44 单测 | [▶ 在线玩](https://yeyocy.github.io/14-hook-lab/web/index.html) · [源码](https://github.com/yeyocy/yeyocy.github.io/tree/main/14-hook-lab) |
| **01** | 合同风险审查基线 | 法律科技 / 规则引擎 | 条款切分 + 法条标注 / 召回 **76.2%** / 准确 100% | [源码](https://github.com/yeyocy/yeyocy.github.io/tree/main/01-contract-risk) |
| **02** | 法律 AI 回答评测器 | AI 评测体系 | 引用/推理/立场/越权四维体检 / **8/8** 回归 | [源码](https://github.com/yeyocy/yeyocy.github.io/tree/main/02-legal-eval) |
| **03** | 声明式工作流编排 | Workflow / DAG | Skill 契约 + 失败降级 / 10 Skill / 3 流程 | [源码](https://github.com/yeyocy/yeyocy.github.io/tree/main/03-legal-workflow) |
| **04** | 劳动争议请求权引擎 | 规则计算 + RAG | 829 条法条 / Decimal 到分 / **22/22** 单测 / 检索 73.3% | [源码](https://github.com/yeyocy/yeyocy.github.io/tree/main/04-labor-calc) |
| **05** | 8 专员案件办理 Agent | Multi-Agent 架构 | 共享 CaseMemory 双流水线 / 一致性 **100%** / 73ms | [源码](https://github.com/yeyocy/yeyocy.github.io/tree/main/05-legal-agent) |
| **06** | 大模型回答质检审计器 | Model Audit | 用确定性引擎核查主流大模型算账 / 零误报 | [源码](https://github.com/yeyocy/yeyocy.github.io/tree/main/06-legal-audit) |
| **07** | 法条检索选型实验 | RAG 量化评测 | BM25 术语鸿沟量化 / 映射增强 **+30pp** | [源码](https://github.com/yeyocy/yeyocy.github.io/tree/main/07-legal-rag) |
| **08** | 律所办案工作台 | 垂直 SaaS / 自动化 | 4 类程序期限自动推算 + 3 种文书生成 | [源码](https://github.com/yeyocy/yeyocy.github.io/tree/main/08-lawfirm) |
| **09** | 电商商品页合规诊断器 | 电商运营 / 广告法 | 搜索覆盖 + 转化要素 + 广告法 / 召回 **93.5%** / F1 96.7% | [源码](https://github.com/yeyocy/yeyocy.github.io/tree/main/09-ecom-diagnose) |
| **10** | 四平台内容选题工作流 | AI 内容生产 | 6 项可用性自检 + 复用合规词库 / 通过率 **90%** | [源码](https://github.com/yeyocy/yeyocy.github.io/tree/main/10-content-workflow) |
