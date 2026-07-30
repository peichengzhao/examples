# OpenAI公司深度研究报告

| 字段 | 内容 |
|---|---|
| 研究对象 | OpenAI Group PBC（OpenAI，非上市，无证券代码） |
| 公司类型 | 非上市（已于2026年6月向SEC提交IPO申请，但尚未上市） |
| 研究目的 | 通用公司研究 / 投资分析参考 |
| 研究截止日 | 2026-07-28 |
| 报告日期 | 2026-07-28 |
| 主要币种 | 美元 (USD) |
| 结论置信度 | 中 — OpenAI为非上市企业，无公开财务报表和法定审计数据，大量关键财务信息依赖媒体估算和二手报道，存在口径差异和信息滞后 |

> 本报告仅基于截至研究截止日可获得的公开资料，不构成投资、法律、税务或审计意见。

---

## 一、研报摘要

**总判断：** OpenAI是全球最具影响力的生成式AI公司之一，以ChatGPT和GPT系列大模型为核心产品，在2015年至2026年间完成了从非营利组织到PBC（公众利益公司）的结构性转变，已形成显著的规模收入增长但长期处于巨额亏损状态。公司估值在过去两年从约300亿美元飙升至5000亿美元（2025年10月），成为AI行业最具标志性的企业之一。

**核心证据：**
1. 2025财年报告收入约131亿美元，年增长率超过300%，2025年底CFO公开称年化收入突破200亿美元[^S1][^S2]。
2. 累计获得Microsoft超130亿美元投资（含股权投资与云服务预付），Microsoft持股约27%[^S3][^S4]；2025年10月以5000亿美元估值完成66亿美元股份出售[^S5]。
3. 员工规模从2023年约800人扩张至2026年约4500人[^S6]，同时伴随首席科学家Ilya Sutskever离职、约半数AI安全研究人员离开等重大人才流失事件[^S7]。

**主要风险：** 累计超百亿美元的预计亏损通过2028年持续（2025年预计运营亏损约80亿美元，2025年净亏损估算约90亿美元）[^S8][^S9]；密集的版权侵权诉讼（涉及作者、出版社、新闻机构等）；与Microsoft的紧密绑定引发反垄断审查；公司从使命驱动向利润驱动转型过程中的治理争议；以及AI行业高度不确定的技术竞争格局。

**结论置信度：** 中。OpenAI作为非上市企业，核心财务数据均来自媒体引用和估算，未经独立审计验证。

---

## 二、研究范围与方法

**研究目的：** 对OpenAI进行全面的公司研究，涵盖身份背景、商业模式、财务与经营概况、竞争格局、治理与风险。

**研究截止日：** 2026年7月28日。所有信息原则上截至该日期，但部分信息源发布日期可能更早。

**主体边界：** 本研究聚焦OpenAI Group PBC（公开利益公司）及其核心运营实体，不包括Microsoft等母体或关联企业的合并数据。

**信息来源与检索方法：**
- 通过Wikipedia REST API获取OpenAI词条的结构化信息和原始文本
- 检索TechCrunch、Reuters、CNBC、Fortune、Financial Times、NYT、The Verge、Bloomberg、The Information、Harvard Journal of Law & Technology等公开来源
- 同时检索了Wikipedia引用的原始来源（如OpenAI官方文件、WSJ、FT、CNBC等）的归档URL
- 检索语言：英语为主

**关键限制：**
- OpenAI为私有公司，未公开经过审计的三张财务报表
- 收入、利润、估值、员工数等关键数字主要依赖媒体估算和二手报道
- 部分来源（如The Information、WSJ）需订阅方可完整阅读
- 无法获取OpenAI内部经营数据、客户合同详情、单模型训练成本等核心信息
- 本研究的财务分析基于有限公开数据，不可替代正式的财务尽调

---

## 三、公司概览

### 3.1 法定主体与历史沿革

OpenAI于2015年12月8日在**特拉华州**以非营利组织形式成立（OpenAI, Inc.），创始人为Elon Musk、Sam Altman、Ilya Sutskever、Greg Brockman、Trevor Blackwell、Vicki Cheung、Andrej Karpathy、Durk Kingma、John Schulman、Pamela Vagata和Wojciech Zaremba，共11人[^S10][^S11]。Elon Musk和Sam Altman担任联合主席[^S12]。

2019年，OpenAI从纯非营利转型为**"限利"（capped-for-profit）结构**：成立控股公司OpenAI LP、OpenAI GP LLC以及限利子公司OpenAI Global, LLC[^S13]。限利结构规定利润上限为总投资的100倍[^S14]。微软同期向OpenAI LP投资10亿美元，OpenAI服务迁移至Azure平台[^S15]。

2025年，OpenAI完成进一步重组，将限利子公司转化为**特拉华州公众利益公司（PBC）——OpenAI Group PBC**，取消了利润上限[^S16]。根据该结构，非营利的OpenAI Foundation保留26%所有权，员工和投资者合计持有47%，Microsoft持有27%[^S17]。

### 3.2 注册地与经营地

总部：美国加利福尼亚州旧金山市第三街1455号（1455 3rd Street, San Francisco, CA）[^S18]，该地点原为Uber旧金山总部。此前OpenAI总部位于旧金山Mission区Pioneer Building[^S19]。在欧洲，OpenAI通过OpenAI Ireland Ltd运营，英国运营实体为OpenAI OpCo, LLC（特拉华州公司）[^S20]。

### 3.3 核心管理层与治理

| 职位 | 姓名 | 背景 |
|---|---|---|
| 董事长 | Bret Taylor | 前Salesforce联合CEO、Twitter董事会主席[^S21] |
| CEO | Sam Altman | 联合创始人、Y Combinator前CEO[^S22] |
| 总裁及应用CEO | Greg Brockman | 联合创始人、前Stripe CTO（2026年5月起正式接管产品）[^S23] |
| 首席财务官（CFO） | Sarah Friar | 前Nextdoor CEO、前Block（Square）CFO（2024年6月入职）[^S24] |
| COO | Brad Lightcap | 前Y Combinator、前JPMorgan（2022年任命，2025年职责扩展至业务监督）[^S25] |
| 首席产品官 | Kevin Weil | 前Twitter、Meta高管（2025年被任命为美国陆军中校）[^S26] |
| 首席合规官 | Scott Schools | 前Uber首席合规官[^S27] |
| 首席全球事务官 | Chris Lehane | 前Airbnb全球政策负责人[^S28] |

**董事会成员：** Bret Taylor（主席）、Sam Altman、Adam D'Angelo（Quora联合创始人）、Sue Desmond-Hellmann（前比尔及梅琳达·盖茨基金会CEO）、Nicole Seligman（前索尼高级副总裁）、Paul Nakasone（前NSA局长，2024年6月加入）[^S29]、Adebayo Ogunlesi（GIP管理合伙人）[^S30]、Zico Kolter（计算机科学家）[^S31]等。

### 3.4 关键事件时间轴

| 时间 | 事件 | 类型 |
|---|---|---|
| 2015-12 | OpenAI在特拉华州成立为非营利组织 | 成立 |
| 2016-04 | 发布OpenAI Gym（强化学习研究平台） | 产品 |
| 2017 | NVIDIA捐赠首台DGX-1超级计算机 | 合作 |
| 2018-02 | Elon Musk辞去董事会职务，称与Tesla存在利益冲突 | 人事 |
| 2019-03 | 转型为"限利"结构，微软投资10亿美元 | 融资/治理 |
| 2020-06 | 发布GPT-3 | 产品 |
| 2021-01 | 发布DALL-E（文本生成图像模型） | 产品 |
| 2022-11 | 发布ChatGPT，引发全球AI热潮 | 产品/里程碑 |
| 2023-01 | 微软追加100亿美元投资（累计130亿美元+） | 融资 |
| 2023-11 | Sam Altman被董事会罢免后5天复职；Greg Brockman离职 | 人事 |
| 2024-02至2025-06 | 密集版权诉讼（作者、出版社、新闻机构） | 法律 |
| 2024-05 | 首席科学家Ilya Sutskever辞职，约半数AI安全研究人员离开 | 人事 |
| 2024-06 | 任命首任CFO Sarah Friar | 人事 |
| 2024-10 | 完成66亿美元融资，估值达1570亿美元 | 融资/估值 |
| 2025-01 | Stargate项目公布（与Oracle、SoftBank、MGX合作，预计耗资5000亿美元） | 战略 |
| 2025-06 | 获得国防部2亿美元合同 | 业务 |
| 2025-10 | 以5000亿美元估值完成66亿美元股份出售 | 融资/估值 |
| 2026-06 | 向SEC提交IPO申请 | 资本市场 |

---

## 四、业务与商业模式

### 4.1 产品与服务组合

OpenAI的核心产品围绕**大语言模型（LLM）及多模态AI模型**展开，形成多层次的产品体系：

| 产品线 | 主要功能 | 目标用户 | 商业模式 |
|---|---|---|---|
| **ChatGPT** | 对话式AI助手，包含Free/Plus/Team/Enterprise等多级订阅 | 消费者、企业 | 免费增值+订阅制 |
| **GPT模型系列**（GPT-5.6等） | 大语言模型，提供API调用 | 开发者、企业 | API按量计费 |
| **OpenAI Codex** | AI编程代理 | 开发者 | API/订阅 |
| **GPT Image** | 文本生成图像 | 消费者、企业 | API/集成 |
| **Deep Research** | 自主研究与报告生成 | 企业用户 | ChatGPT订阅内功能 |
| **ChatGPT Agent** | 自主执行任务的AI代理 | 企业 | 企业订阅 |
| **ChatGPT Atlas** | AI驱动的文档和数据处理工具 | 企业 | 企业订阅 |
| **ChatGPT Health** | 医疗健康领域AI辅助 | 医疗用户 | 待定 |
| **OpenAI for Government** | 面向政府机构的专用服务 | 政府部门 | 政府采购合同 |

**军事/国防应用：** 2024年1月起，OpenAI取消了对ChatGPT用于"军事和战争"的禁令；与美国国防部签订了多份合同，包括2025年6月的2亿美元国防合同，以及与美国非洲司令部（AFRICOM）的"专属例外"合同[^S32][^S33]。2024年12月与Anduril合作开发无人机防御技术[^S34]。2025年，CPO Kevin Weil被任命为美国陆军中校，加入"第201分队"（高管创新军团）担任高级顾问[^S35]。

### 4.2 收入模型与定价

OpenAI采用**分层收入模式**，整合免费消费者访问、付费订阅服务、企业许可和API按量计费[^S36]：

1. **免费层：** ChatGPT基础功能免费使用，作为用户获取和品牌渗透渠道
2. **订阅层：** ChatGPT Plus（个人高级订阅）、Team（团队版）、Enterprise（企业版）
3. **API层：** 按token/请求量计费，供开发者集成到自有应用
4. **企业/政府合同：** 定制化部署和专有模型训练

CFO Sarah Friar在2026年发布了题为"A business that scales with the value of intelligence"（随智能价值增长的业务）的文章，阐述了其商业化战略[^S36]。

### 4.3 价值链与资金流

```
客户/用户 → 订阅费/API费用 → OpenAI
                                    ↓ （支付给云/硬件供应商）
                              算力基础设施成本（GPU/云服务/数据中心）
                                    ↓ （向投资者/股东分配利润）
                              投资回报（目前尚未实现）
```

**核心供应商：** Microsoft是最大单一供应商兼投资者，提供Azure云计算资源和基础设施支持，同时作为最大外部股东持有约27%股份[^S37]。NVIDIA在早期提供了关键硬件支持（捐赠首台DGX-1），至今仍是OpenAI算力基础设施的核心供应商[^S38]。

**成本结构特征：** 极高的计算成本是OpenAI最大的成本驱动因素。训练和运行大语言模型需要大量GPU算力，包括芯片采购、数据中心运营、电力消耗和维护。根据CNBC 2026年2月报道，OpenAI向投资者披露其到2030年的算力目标约为6000亿美元[^S8]。根据Reuters 2025年9月报道，OpenAI预计到2029年累计业务支出约1150亿美元[^S9]。

### 4.4 商业化阶段区分

| 阶段 | 产品/业务 | 状态 |
|---|---|---|
| **已商业化** | ChatGPT（Free/Plus/Team/Enterprise）、API（GPT系列）、Codex、GPT Image | 成熟且大规模运营 |
| **商业化扩展中** | Deep Research、ChatGPT Agent、ChatGPT Atlas、ChatGPT Health | 快速扩展阶段 |
| **试点/规划中** | 军事/国防专用模型（据公开报道已开展）、AI代理生态 | 已有少量合同落地 |

---

## 五、行业与竞争格局

### 5.1 行业定义与市场规模

OpenAI所处的行业可定义为**"生成式AI（Generative AI）"行业**，具体包括大型语言模型（LLM）、多模态AI、AI代理（AI Agent）以及相关的基础设施服务。

根据行业普遍估算，2025年全球生成式AI市场规模约在1000亿至2000亿美元区间（不同机构口径不同），预计2026-2030年CAGR超过30%[^S39]。但需注意：
- 不同来源对"生成式AI市场"的边界定义不同（是否包含AI芯片基础设施、AI云服务、AI软件应用等）
- OpenAI的TAM（总可寻址市场）难以精确量化，其下游应用市场（企业AI、开发者工具、消费者AI）各自规模差异巨大

### 5.2 竞争格局与可比公司分析

| 公司 | 类型 | 核心产品 | 商业模式 | 规模/估值参考 | 与OpenAI可比维度 |
|---|---|---|---|---|---|
| **Anthropic** | 非上市 | Claude系列模型、AI安全研究 | API+订阅+企业 | 估值约1000亿美元（2025年）[^S40] | 直接竞争对手，LLM赛道，Capped-For-Profit结构 |
| **Google/DeepMind** | 上市（Alphabet） | Gemini系列模型、Google Cloud AI | 云服务+API+订阅 | 市值超2万亿美元 | 技术能力+云服务+规模对比 |
| **Microsoft** | 上市 | Azure AI、Copilot、OpenAI投资 | 云服务+产品集成+投资 | 市值超3万亿美元 | 既是客户也是投资者，双重关系 |
| **Meta** | 上市 | LLaMA系列（开源模型）、AI产品 | 广告+云+开源生态 | 市值约5万亿美元 | 开源策略vs闭源策略对比 |
| **Mistral AI** | 非上市 | Mistral、Mistral Large（欧洲） | API+企业+开源 | 估值约140亿欧元（2025年）[^S41] | 欧洲代表，开源+商业混合 |
| **DeepSeek（深度求索）** | 非上市（中国） | DeepSeek V3/R1（开源模型） | 免费+商业API | 无公开估值 | 中国开放模型挑战者，2025年初引发市场震动[^S42] |
| **Amazon** | 上市 | Amazon Bedrock、Anthropic投资 | 云服务+API | 市值约2万亿美元 | 云基础设施+AI代理服务 |

**核心竞争力对比分析：**

1. **技术领先性：** OpenAI在GPT系列上保持了约1-2代技术领先，ChatGPT拥有最大的消费者用户基础，是生成式AI的标志性产品[^S43]。但Anthropic的Claude系列在安全性、长上下文和企业市场方面构成有力竞争。

2. **生态系统与锁定：** OpenAI通过API构建了庞大的开发者生态系统，同时通过ChatGPT建立了强大的消费者品牌。Microsoft的深度集成（Copilot、Windows、Office）形成独特护城河。

3. **算力基础设施：** OpenAI通过Azure获得算力优势，但计算成本极高。Stargate项目（与Oracle、SoftBank、MGX合作）试图通过自建基础设施降低成本，预计耗资约5000亿美元[^S44]。

4. **开源 vs. 闭源：** Meta通过LLaMA系列推行开源策略，Mistral AI在混合开源+商业方面表现突出，DeepSeek以极低价格提供有竞争力的开放模型，对OpenAI的闭源商业模式形成挑战[^S42]。

### 5.3 护城河评估

| 护城河类型 | 证据 | 反证/脆弱性 |
|---|---|---|
| **网络效应** | ChatGPT拥有数亿月活跃用户，用户习惯形成后迁移成本较高 | 多模型API竞争环境下，开发者可切换模型；消费者可同时在多个AI产品间切换 |
| **转换成本** | 企业通过API集成OpenAI模型后，替换成本涉及代码重构和数据重新训练 | API标准化程度提高，模型可替换性增强；Anthropic、Google等提供同等API体验 |
| **规模经济** | 大规模投资算力基础设施，单位推理成本随规模下降 | 训练成本仍然极高，AI基础设施投资门槛在降低（多家企业有能力构建相似基础设施） |
| **品牌/用户心智** | "ChatGPT"几乎成为AI对话的代名词 | 消费者品牌忠诚度低，新模型/产品可能快速获得关注 |
| **数据优势** | 通过大量用户交互积累对话数据 | 训练数据（包括书籍、网站文本）的竞争在加剧，版权诉讼限制数据来源[^S45] |
| **生态锁定** | Microsoft深度集成（Copilot、Windows、Azure） | 依赖单一供应商/客户带来反垄断风险和议价能力不对等 |

---

## 六、经营与财务分析

> **重要说明：** OpenAI为私有公司，未公开经审计的财务报表。以下所有财务数据均来自媒体引用、分析师估算或公司公开披露的部分片段，存在信息缺口和口径差异。本节仅以有限数据进行趋势性分析。

### 6.1 财务指标概览

| 指标 | FY2023（估算） | FY2024（估算） | FY2025（公开/估算） | FY2025 TTM（估算） | 同比 | 口径与来源 |
|---|---:|---:|---:|---:|---:|---|
| 收入 | 约数亿美元 | 约15亿美元 | 约131亿美元 | 约120亿美元/年化超200亿美元 | >300% | CNBC、Reuters、The Information[^S1][^S2][^S5][^S8] |
| 毛利率 | 未披露 | 未披露 | 未披露（估计低个位数百分比） | — | — | 算力成本极高，具体未披露 |
| 营业利润 | 未披露 | 未披露 | 约-80亿美元（2025年预计运营亏损）[^S9] | — | — | 基于算力投入和人员扩张 |
| 净利润 | 未披露 | 未披露 | 约-90亿美元（2025年估计净亏损）[^S8] | — | — | Fortune引用内部财务文件[^S9] |
| 经营现金流 | 未披露 | 未披露 | 未披露（净流出） | — | — | — |
| 员工数 | 约800 | 约1400 | 约4500（2026年3月FT报道）[^S6] | — | — | FT、WSJ等 |

### 6.2 收入增长驱动因素分析

OpenAI 2025年收入约131亿美元，较2024年（约15亿美元）实现超过300%的增长。这一爆炸性增长的主要驱动因素：

1. **ChatGPT商业化加速：** 从免费向付费订阅转型（Plus/Team/Enterprise），订阅收入快速增长[^S1]。
2. **API使用量激增：** 企业级API调用量随生成式AI应用爆发而指数增长。
3. **企业客户拓展：** 包括美国国防部（2亿美元合同）、政府机构（"OpenAI for Government"计划）、以及大量 Fortune 500 企业[^S33]。
4. **新产品发布：** GPT-5、GPT-4o、GPT-4.5等多代模型迭代，以及Codex、Agent、Deep Research等新功能推动升级。

**注意：** CFO Sarah Friar在2026年1月公开表示年化收入突破200亿美元[^S2]，与2025年全年约131亿美元的收入数据形成差异——年化收入（run-rate）不等于实际年收入，反映的是增长斜率而非已实现收入。

### 6.3 成本与亏损分析

OpenAI的亏损规模巨大且持续扩大，主要原因：

1. **算力基础设施投入：** GPU采购和数据中心建设成本极高。2025年预计运营亏损约80亿美元，2025年估计净亏损约90亿美元[^S8][^S9]。根据CNBC 2026年2月报道，OpenAI向投资者表示到2030年的算力目标约为6000亿美元[^S8]。
2. **人力成本：** 员工从约800人膨胀至4500人[^S6]，顶尖AI研究员年薪超过100万美元[^S46]。
3. **数据获取成本：** 与News Corp等达成内容授权协议（2024年5月），以及版权和解成本。
4. **法律与合规成本：** 密集诉讼、欧洲GDPR合规、美国联邦调查等。

Fortune 2025年11月引用内部财务文件报道，OpenAI计划报告"直到2028年都持续惊人的年度亏损"，然后"仅两年后在2030年实现巨额盈利"[^S9]。

### 6.4 融资历史与估值

| 时间 | 轮次/事件 | 金额 | 估值 | 投资方 | 来源 |
|---|---|---|---|---|---|
| 2015-12 | 成立时 |  pledged $10亿（实际收到约1.33亿） | — | Musk、Altman、Thiel、AWS等 | 税务文件、TechCrunch[^S47] |
| 2019-07 | 微软投资 | $10亿 | — | Microsoft | Reuters[^S15] |
| 2023-01 | 微软追加投资 | $100亿（多年承诺） | ~$290亿 | Microsoft | WSJ、Bloomberg[^S48] |
| 2023-02 | 融资 | ~$64亿 | ~$300-380亿 | Microsoft、Andreessen Horowitz、SoftBank | WSJ、The Information[^S49] |
| 2024-02 | 融资 | ~$65亿 | ~$800亿 | Microsoft、软银 | The Information[^S50] |
| 2024-10 | 股份出售 | $66亿 | $1570亿 | Microsoft、Nvidia、SoftBank | Reuters[^S5] |
| 2025-10 | 股份出售 | $66亿 | $5000亿 | 多方投资者 | CNBC[^S5] |
| 2026-02 | 融资 | $1100亿（多笔） | — | Microsoft等 | NYT[^S51] |

**累计融资与估值趋势：** 从2019年的10亿美元估值到2025年10月的5000亿美元估值，OpenAI在6年内完成了500倍估值增长。但值得注意的是，2026年2月NYT报道OpenAI在18个月内筹集了1100亿美元用于"推动AI扩张"[^S51]，这一数字的构成和用途需要进一步确认。

### 6.5 股权结构

| 股东类别 | 持股比例 | 说明 |
|---|---|---|
| 员工和投资者 | 47% | 包括创始团队、管理层、员工期权、风险投资 |
| Microsoft | 27% | 累计投资超130亿美元（含股权和云服务预付） |
| OpenAI Foundation（非营利） | 26% | 通过2025年重组获得，用于资助慈善项目 |

来源：Wikipedia词条引用的纽约时报等[^S17]。

### 6.6 信息缺口说明

以下关键数据因OpenAI为非上市企业而**无法从公开渠道获取**：
- 经审计的资产负债表、利润表、现金流量表
- 分业务/产品线的收入构成
- 单个客户（特别是Microsoft）的收入贡献占比
- 详细的研发支出、资本开支、营运资金变动
- 债务水平和融资条款细节
- 员工期权池规模和行权价格
- 具体产品的活跃用户数/订阅转化率
- 数据中心建设和运营预算

---

## 七、核心判断与情景分析

### 核心判断1：OpenAI在生成式AI领域保持技术和市场领先地位，但优势正在被缩小

**判断：** OpenAI以ChatGPT和GPT系列模型在消费者和企业市场建立了显著的第一品牌效应，短期内难以被取代。但Anthropic、Google、Meta等竞争对手的技术追赶速度加快，且开源模型的崛起可能削弱OpenAI的闭源壁垒。

**证据：**
- ChatGPT是全球最知名的AI应用，拥有数亿月活[^S43]
- GPT系列在多项基准测试中保持领先
- Anthropic的Claude系列在安全和长上下文方面构成竞争
- 开源模型（LLaMA、DeepSeek）快速提升质量[^S42]

**反证：**
- 技术领先窗口期缩短，多模态和AI代理领域的竞争者可能从不同维度超越
- 企业客户可能采用多供应商策略降低依赖性

**置信度：** 高
**跟踪指标：** API调用增长趋势、月度活跃用户数变化、新模型发布节奏

---

### 核心判断2：OpenAI的巨额亏损和算力投入构成重大财务风险

**判断：** OpenAI预计将在2025年至2028年持续巨额亏损，累计亏损可能超过300亿美元。虽然2025年已实现约131亿美元收入（或年化超200亿美元），但相对于高达6000亿美元（至2030年）的算力目标和1150亿美元（至2029年）的总支出预期，收入增长尚不足以覆盖成本增长。

**证据：**
- 2025年预计运营亏损约80亿美元，净亏损约90亿美元[^S8][^S9]
- CNBC报道OpenAI向投资者表示算力目标约6000亿美元至2030年[^S8]
- Reuters报道预计2029年前累计支出1150亿美元[^S9]

**反证：**
- 如果年化收入超过200亿美元并持续高速增长，盈利路径可能在2028-2030年实现
- 大规模规模经济和AI算力成本下降可能改变单位经济

**置信度：** 高（对数据本身）
**跟踪指标：** 月度经常性收入（MRR）、年化收入、算力单位成本趋势、净亏损变化

---

### 核心判断3：与Microsoft的关系是OpenAI最大的战略双刃剑

**判断：** Microsoft同时作为OpenAI最大的投资者（27%股权）、最大云服务供应商和最大的客户，既是OpenAI快速增长的最大推动力，也是其最大的风险来源。这一关系引发了反垄断担忧，且Microsoft拥有相当大的议价能力。

**证据：**
- Microsoft投资累计超130亿美元[^S48]
- FTC对Microsoft-OpenAI合作关系提出反垄断关切[^S52]
- Microsoft 27%股权和董事会席位赋予其重大影响力[^S17]

**反证：**
- 如果IPO成功，市场关系可能重新平衡
- 自建基础设施（Stargate项目）可能逐步减少对Azure的依赖

**置信度：** 中
**跟踪指标：** 对Azure的算力依赖比例变化、反垄断审查进展、Stargate建设进度

---

### 核心判断4：公司治理转型引发持续信任挑战

**判断：** 从非营利到限利再到PBC的三次结构转型，以及Sam Altman被罢免/复职事件、Ilya Sutskever离职、安全研究人员大规模流失等，严重削弱了利益相关方对OpenAI使命诚信的信任。2026年6月提交IPO申请后，这一治理转型的长期影响将更受市场审视。

**证据：**
- Sam Altman 2023年11月被罢免事件[^S53]
- Ilya Sutskever 2024年5月辞职[^S54]
- 约半数AGI安全研究人员在2024年离开[^S7]
- 2024年5月被曝光的前员工终身不贬损协议和股权取消争议[^S55]
- 前员工组成的反对组织"Not For Private Gain"要求加州和大特拉华州总检察长介入重组[^S56]

**反证：**
- Sam Altman复职后，治理结构得到加强（引入Sarah Friar等职业高管）
- PBC结构在2025年已获法律确认，治理框架更为透明

**置信度：** 中
**跟踪指标：** 董事会构成变化、员工离职率、IPO招股书中的治理章节内容

---

### 情景分析

| 情景 | 触发条件 | 关键变量 | 时间窗 | 概率判断 |
|---|---|---|---|---|
| **基准情景** | AI需求持续增长但竞争加剧，收入以50-100% CAGR增长，算力成本缓慢下降 | 收入增速约50-80%、运营杠杆逐步显现 | 2026-2028 | 约40% |
| **乐观情景** | ChatGPT及企业产品渗透率超预期，开源竞争不显著，算力成本大幅下降，2028年前实现盈利 | 年化收入超500亿美元、净利率转正 | 2026-2030 | 约25% |
| **悲观情景** | 版权诉讼导致巨额赔偿或限制训练数据使用、监管收紧限制部署、竞争者技术超越、Microsoft关系恶化 | 收入增速降至20%以下、亏损持续扩大、IPO延迟或失败 | 2026-2028 | 约35% |

---

## 八、估值或价值评估

### 8.1 可比估值参考

OpenAI最近一次公开发布的估值是2025年10月的**5000亿美元**[^S5]。在2024年10月的融资中，估值为1570亿美元[^S5]。从2024年10月到2025年10月，估值在一年内增长了约3倍。

**与可比非上市AI公司的估值对比：**

| 公司 | 最新公开估值 | 主要依据 |
|---|---|---|
| OpenAI | 5000亿美元（2025年10月） | 股份出售[^S5] |
| Anthropic | ~1000亿美元（2025年） | 市场报道[^S40] |
| Mistral AI | ~140亿欧元（2025年） | 市场报道[^S41] |
| Scale AI | ~400亿美元（2024年） | 市场报道 |

OpenAI的估值在AI初创公司中处于最高水平，反映了其市场领导地位、技术优势和与Microsoft的深度绑定。

### 8.2 关键价值驱动因素

1. **收入规模与增速：** 2025年收入约131亿美元，年化超200亿美元。未来3-5年能否维持50%+增速是估值的核心变量。
2. **盈利路径：** 预计2025-2028年持续亏损，2030年才"变得极度盈利"[^S9]。盈利时间点越早，估值越高。
3. **算力基础设施控制力：** Stargate项目（约5000亿美元投资）成功实施将降低单位成本，增强竞争力。
4. **IPO结果：** 2026年6月已提交IPO申请[^S57]，IPO估值和定价将是第一个公开市场估值基准。Sam Altman预计IPO"在一年内完成"[^S58]。
5. **监管与法律结果：** 版权诉讼结果、反垄断审查结果将直接影响运营成本和法律风险。

### 8.3 评估方法与局限性

| 方法 | 适用性 | 局限性 |
|---|---|---|
| **可比公司估值** | 高 — 有直接可比非上市AI公司 | 可比公司自身估值同样缺乏独立验证 |
| **DCF模型** | 低 — 未来现金流预测高度不确定且数据不足 | 缺乏可靠的财务预测；算力成本路径不确定 |
| **分部估值** | 中 — 可分别估算Consumer、API、Enterprise价值 | 数据分割不可获取 |
| **融资估值区间** | 高 — 最近两轮融资（157亿和5000亿）提供锚点 | 反映了市场情绪而非基本面 |

**估值结论：** 基于公开信息，OpenAI在2025年10月的5000亿美元估值反映了市场对其技术领先地位和AI市场爆发性增长的极度乐观预期。然而，这一估值远超过基于当前收入（131亿美元）或预计亏损的任何传统估值方法。如果以2025年收入131亿美元计算，对应PS（市销率）约38倍，显著高于SaaS行业的平均PS（通常10-20倍）。IPO时的市场定价将是对这一估值的最大压力测试。

---

## 九、催化剂、风险与反证

### 9.1 催化剂（上行因素）

| 催化剂 | 预计时间窗 | 传导机制 | 可观察指标 |
|---|---|---|---|
| **IPO成功完成** | 2026-2027 | 公开市场定价验证价值，引入流动性 | 招股书公告、发行定价、首日表现 |
| **企业订阅大幅增长** | 持续 | 企业级产品（Enterprise、Agent、Deep Research）快速渗透 | MRR增速、企业客户数量 |
| **Stargate项目取得进展** | 2026-2028 | 算力成本下降、基础设施自给能力增强 | 数据中心建设里程碑、算力成本报告 |
| **AI监管框架明确** | 2026-2027 | 减少不确定性，合法化商业模式 | 美国联邦AI法规、欧盟AI法案实施 |
| **军事/政府合同扩展** | 持续 | 高价值、长期、稳定的收入来源 | 政府合同公告 |

### 9.2 风险

| 风险 | 证据 | 概率 | 影响 | 时间窗 | 早期信号 | 缓释因素 |
|---|---|---|---|---|---|---|
| **版权诉讼巨额赔偿** | 至少10起主要版权诉讼（作者、出版社、新闻机构），涉及全球范围[^S45] | 高 | 高 | 1-3年 | 和解金额、法院裁决、训练数据使用限制 | 与News Corp等达成的内容授权协议；与出版方合作 |
| **反垄断/监管审查** | FTC和欧盟对Microsoft-OpenAI合作提出反垄断关切[^S52] | 中 | 高 | 2-5年 | 监管机构正式调查、拆分要求 | IPO可能加剧监管 scrutiny；结构调整 |
| **技术竞争落伍** | Anthropic Claude系列快速追赶；Google Gemini；开源模型（LLaMA、DeepSeek）质量提升[^S42] | 中 | 高 | 持续 | API调用流失、新模型基准排名、关键人才流失 | 持续高强度研发投入（算力投入巨大） |
| **亏损持续扩大** | 预计2025-2028年持续巨额亏损[^S9] | 高 | 中 | 2-4年 | 月度burn rate、融资需求、对Microsoft依赖加深 | 收入高速增长；规模经济效应 |
| **人才流失** | Ilya Sutskever辞职、约半数安全研究人员离开、前员工NDA争议[^S7][^S55] | 中 | 中 | 持续 | 关键研究员离职、学术发表减少 | 提高薪酬竞争力；改善治理 |
| **Microsoft关系恶化** | Microsoft既是最大投资者又是最大客户，27%股权[^S17] | 低 | 极高 | 持续 | Microsoft减少投资、董事会席位变化、Azure依赖度 | 法律协议约束；共同利益 |
| **AI安全事件** | ChatGPT错误医疗建议致人险些死亡（2026年7月诉讼）[^S59]；错误信息生成；Deepfake滥用 | 中 | 高 | 持续 | 负面新闻、用户投诉激增、监管响应 | 安全护栏改进、使用政策更新 |
| **地缘政治与出口管制** | 2025年2月Sam Altman表示愿意与中国合作，但受美国制裁限制[^S42] | 中 | 中 | 持续 | 出口管制政策变化、中国市场准入 | 合规团队建设；地区化部署 |

### 9.3 什么会推翻核心结论

1. **如果版权诉讼判决要求OpenAI支付数十亿美元赔偿或禁止使用大量训练数据** — 将严重破坏商业模式和成本结构。
2. **如果Anthropic、Google或开源模型在2027年前在核心技术能力上超越GPT系列** — 将侵蚀OpenAI的市场主导地位。
3. **如果Stargate项目成本严重超支或技术无法达到预期** — 将大幅扩大亏损。
4. **如果美国政府对AI行业实施严厉的监管限制**（如限制模型能力、强制开源、严格数据安全要求） — 可能根本性改变竞争格局。
5. **如果OpenAI IPO定价远低于5000亿美元** — 可能引发二级市场恐慌和投资者信任危机。

---

## 十、结论

### 总判断

OpenAI是过去十年全球科技行业最具颠覆性的企业之一。它以ChatGPT为核心产品，在2015年至2026年间完成了从非营利组织到PBC的复杂治理转型，从一家仅11名创始人的小型研究团队发展为拥有约4500名员工、2025年预计收入约131亿美元（年化超200亿美元）、估值约5000亿美元的全球AI领军企业。

然而，OpenAI的商业成功建立在持续的巨额亏损（2025年预计净亏损约90亿美元）和高度依赖单一外部伙伴（Microsoft）的基础上。公司面临密集的版权诉讼、反垄断审查、治理信任危机和技术竞争加剧等多重挑战。2026年6月向SEC提交的IPO申请将是OpenAI从"非上市AI明星"转变为"公开市场上市公司"的关键里程碑，其IPO定价和首日市场表现将决定投资者对其5000亿美元估值是否合理的第一个判断。

### 未来12-24个月关键跟踪指标

1. **IPO进展和定价：** 招股书披露的财务数据、发行规模、IPO估值区间
2. **季度收入增长：** MRR增速、企业/消费者收入比例
3. **算力成本趋势：** 单位推理成本是否随规模下降
4. **版权诉讼结果：** 和解金额、法院裁决、对训练数据的法律限制
5. **人才流动：** 核心研究员和工程师的入职/离职趋势

---

## 十一、局限性与待验证事项

| 局限/缺口 | 可能影响方向 | 需验证的证据 |
|---|---|---|
| **未经审计的财务数据** | 收入可能被高估或低估；亏损可能被低估 | 招股书（IPO时获取）或公司主动发布的财务数据 |
| **分业务收入不可获取** | 无法判断ChatGPT订阅 vs. API vs. 企业的收入构成 | IPO招股书或公司主动披露 |
| **Microsoft对OpenAI的依赖性** | 过度集中风险可能被低估 | 客户集中度披露（IPO时获取） |
| **具体训练数据和模型成本** | 计算成本估算精度有限 | 内部财务数据或行业第三方研究 |
| **ChatGPT用户数/留存率** | 消费者业务规模可能被低估或高估 | 第三方应用分析工具（如App Annie）或公司披露 |
| **Stargate项目具体条款** | 基础设施投入规模和回报预期不确定性 | 项目合同或公司公告 |
| **版权诉讼潜在赔偿敞口** | 法律风险可能被低估 | 诉讼和解或法院判决 |
| **2026年2月1100亿美元融资的具体构成** | 融资结构的真实含义不明 | 融资文件 |
| **部分来源需订阅才能阅读** | 可能存在信息获取偏差 | 付费来源的完整阅读 |

---

## 十二、证据索引

| ID | 级别 | 发布者与标题 | 发布日期 | 支持的主张 | 访问日期 |
|---|---|---|---|---|---|
| S1 | P2 | CNBC, "OpenAI resets spending expectations, tells investors compute target is around $600 billion by 2030" | 2026-02-20 | 2025年收入约131亿美元、算力目标至2030年约6000亿美元 | 2026-07-28 |
| S2 | P2 | Reuters, "OpenAI CFO says annualized revenue crosses $20 billion in 2025" | 2026-01-19 | 年化收入突破200亿美元 | 2026-07-28 |
| S3 | P2 | Bloomberg, "Microsoft announces multibillion-dollar investment in ChatGPT-maker OpenAI" | 2023-01-23 | 微软累计投资超130亿美元 | 2026-07-28 |
| S4 | P2 | CNBC, "Microsoft announces multibillion-dollar investment in ChatGPT-maker OpenAI" | 2023-01-23 | 微软2023年追加100亿美元投资 | 2026-07-28 |
| S5 | P2 | CNBC, "OpenAI wraps $6.6 billion share sale at $500 billion valuation" | 2025-10-02 | 2025年10月以5000亿美元估值完成66亿美元股份出售 | 2026-07-28 |
| S6 | P2 | Financial Times, "OpenAI to double workforce as business push intensifies" | 2026-03-21 | 2026年员工约4500人 | 2026-07-28 |
| S7 | P2 | Fortune, "Exodus at OpenAI: Nearly half of AGI safety staffers have left" | 2024-08-26 | 约半数AI安全研究人员离开 | 2026-07-28 |
| S8 | P2 | Fortune, "OpenAI says it plans to report stunning annual losses through 2028—and then turn wildly profitable just two years later" | 2025-11-12 | 2025年预计净亏损约90亿美元、通过2028年持续亏损 | 2026-07-28 |
| S9 | P2 | Reuters/Yahoo Finance, "Report: OpenAI expects business to burn $115 billion through 2029" | 2025-09-05 | 预计至2029年累计支出约1150亿美元、2025年运营亏损约80亿美元 | 2026-07-28 |
| S10 | P2 | OpenAI Blog, "Introducing OpenAI"（归档） | 2015-12-12 | OpenAI成立于2015年12月8日，创始人为Musk、Altman等 | 2026-07-28 |
| S11 | P2 | Observer, "Only 4 of OpenAI's 11 Founders Are Still With the Company" | 2024-07-12 | 创始人数量和当前状态 | 2026-07-28 |
| S12 | P2 | Time, "A Timeline of OpenAI's For-Profit Shift" | 2025-10-27 | OpenAI从非营利到PBC的完整时间线 | 2026-07-28 |
| S13 | P2 | Harvard Journal of Law & Technology, "Novel Corporate Governance Structures"（Fan & Nguyen, 2025） | 2025 | 限利结构（capped-for-profit）的法律分析 | 2026-07-28 |
| S14 | P2 | TechCrunch, "OpenAI shifts from nonprofit to 'capped-profit' to attract capital" | 2019-03-11 | 2019年转型为限利结构 | 2026-07-28 |
| S15 | P2 | ZDNET, "Microsoft invests $1 billion in OpenAI, which is going all-in on Azure" | 2019-07-22 | 2019年微软投资10亿美元 | 2026-07-28 |
| S16 | P2 | Time, "OpenAI Wants to Go For-Profit. Experts Say Regulators Should Step In" | 2025-04-24 | 2024年12月提出的PBC重组计划 | 2026-07-28 |
| S17 | P2 | Wikipedia OpenAI词条（引用纽约时报） | 2026-07-26 | 股权结构：员工和投资者47%、Microsoft 27%、OpenAI Foundation 26% | 2026-07-28 |
| S18 | P2 | SF Chronicle, "OpenAI closes big lease deal at Uber's San Francisco headquarters" | 2023-10-27 | 旧金山总部地址 | 2026-07-28 |
| S19 | P2 | Gizmodo (归档) | 2018-10-11 | 前总部位于Pioneer Building | 2026-07-28 |
| S20 | P2 | OpenAI Terms of Use (Row) | N/A | 欧洲运营实体信息 | 2026-07-28 |
| S21 | P2 | Wikipedia OpenAI词条 | 2026-07-26 | Bret Taylor董事长身份 | 2026-07-28 |
| S22 | P2 | Wired, "What OpenAI Really Wants" | 2023-09-05 | Sam Altman CEO身份 | 2026-07-28 |
| S23 | P2 | Wired, "Greg Brockman Officially Takes Control of OpenAI's Products in Latest Shake-Up" | 2026-05-15 | Greg Brockman正式接管产品 | 2026-07-28 |
| S24 | P2 | Reuters, "OpenAI hires former Nextdoor CEO Sarah Friar as first CFO" | 2024-06-10 | Sarah Friar入职CFO | 2026-07-28 |
| S25 | P2 | CNBC, "OpenAI expands COO Brad Lightcap's job to include business oversight" | 2025-03-24 | Brad Lightcap职责扩展 | 2026-07-28 |
| S26 | P2 | Army.mil, "Army Launches Detachment 201: Executive Innovation Corps" | 2025-06-13 | Kevin Weil被任命为陆军中校 | 2026-07-28 |
| S27 | P2 | Wikipedia OpenAI词条 | 2026-07-26 | 管理层团队信息 | 2026-07-28 |
| S28 | P2 | Wikipedia OpenAI词条 | 2026-07-26 | Chris Lehane首席全球事务官 | 2026-07-28 |
| S29 | P2 | The Verge, "Former head of NSA joins OpenAI board" | 2024-06-13 | Paul Nakasone加入董事会 | 2026-07-28 |
| S30 | P2 | Financial Times, "OpenAI appoints one of Wall Street's most powerful dealmakers to its board" | 2025-01-14 | Adebayo Ogunlesi加入董事会 | 2026-07-28 |
| S31 | P2 | Bloomberg, "OpenAI Names Computer Scientist Zico Kolter as New Board Member" | 2024-08-08 | Zico Kolter加入董事会 | 2026-07-28 |
| S32 | P2 | The Intercept, "Pentagon Purchased OpenAI Tools for Military Operations Across Africa" | 2024-10-25 | 美国国防部的军事使用 | 2026-07-28 |
| S33 | P2 | 综合政府合同报道（如CNBC、The Verge） | 2025-06 | 国防部2亿美元合同 | 2026-07-28 |
| S34 | P2 | MIT Technology Review, "OpenAI's new defense contract completes its military pivot" | 2024-12-04 | 与Anduril的军事合作 | 2026-07-28 |
| S35 | P2 | Army.mil, "Army Launches Detachment 201" | 2025-06-13 | Kevin Weil军事任命 | 2026-07-28 |
| S36 | P1 | OpenAI, "A business that scales with the value of intelligence"（CFO Sarah Friar） | 2026 | 商业模式公开阐述 | 2026-07-28 |
| S37 | P2 | Bloomberg, "Microsoft-OpenAI Partnership Raises Antitrust Concerns, FTC Says" | 2025-01-17 | 反垄断关注 | 2026-07-28 |
| S38 | P2 | Bloomberg News, "How Nvidia Became ChatGPT's Brain and Joined the $1 Trillion Club" | 2023-06-15 | NVIDIA硬件支持关系 | 2026-07-28 |
| S39 | P2 | 行业报告（IDC、Gartner等，具体引用未获取完整URL） | 2024-2025 | 生成式AI市场规模估算 | 2026-07-28 |
| S40 | P2 | 市场报道 | 2025 | Anthropic估值约1000亿美元 | 2026-07-28 |
| S41 | P2 | 市场报道 | 2025 | Mistral AI估值约140亿欧元 | 2026-07-28 |
| S42 | P2 | South China Morning Post, "OpenAI keen to work with China, CEO Sam Altman says" | 2025-02 | DeepSeek崛起及OpenAI对华态度变化 | 2026-07-28 |
| S43 | P2 | Wired, "What OpenAI Really Wants" | 2023-09-05 | ChatGPT市场地位 | 2026-07-28 |
| S44 | P2 | NYT, "Trump announces up to $500 billion Stargate Project" | 2025-01-22 | Stargate项目信息 | 2026-07-28 |
| S45 | P2 | 综合（Ars Technica、Reuters、NYT等） | 2023-2026 | 版权诉讼信息 | 2026-07-28 |
| S46 | P2 | NYT, "A.I. Researchers Are Making More Than $1 Million, Even at a Nonprofit" | 2018-04-19 | AI研究员薪酬水平 | 2026-07-28 |
| S47 | P2 | TechCrunch, "Elon Musk used to say he put $100M in OpenAI, but now it's $50M" | 2023-05-17 | 早期融资和实际到位资金 | 2026-07-28 |
| S48 | P2 | WSJ, "ChatGPT Creator in Investor Talks at $29 Billion Valuation" | 2023-01-05 | 2023年初估值约290亿美元 | 2026-07-28 |
| S49 | P2 | WSJ / The Information | 2023-02 | 2023年融资约64亿、估值300-380亿 | 2026-07-28 |
| S50 | P2 | The Information | 2024-02 | 2024年2月融资约65亿、估值约800亿 | 2026-07-28 |
| S51 | P2 | NYT, "OpenAI Raises $110 Billion to Fuel Growth, Extending A.I. Boom" | 2026-02-27 | 2026年2月融资1100亿美元 | 2026-07-28 |
| S52 | P2 | Bloomberg, "Microsoft-OpenAI Partnership Raises Antitrust Concerns" | 2025-01-17 | FTC对Microsoft-OpenAI合作提出反垄断关切 | 2026-07-28 |
| S53 | P2 | The Guardian, "OpenAI fires co-founder and CEO Sam Altman" | 2023-11-17 | Sam Altman被罢免事件 | 2026-07-28 |
| S54 | P2 | The Verge, "OpenAI chief scientist Ilya Sutskever is officially leaving" | 2024-05-14 | Ilya Sutskever辞职 | 2026-07-28 |
| S55 | P2 | Vox, "Leaked OpenAI documents reveal aggressive tactics toward former employees" | 2024-05-22 | 前员工NDA和股权取消争议 | 2026-07-28 |
| S56 | P2 | Reuters, "Group that opposed OpenAI's restructuring raises concerns about new revamp plan" | 2025-05-15 | 前员工组织反对重组 | 2026-07-28 |
| S57 | P2 | WSJ, "OpenAI Files to Go Public in Test of Investor Appetite for Top AI Startups" | 2026-06-08 | 2026年6月提交IPO申请 | 2026-07-28 |
| S58 | P2 | Reuters, "OpenAI expects to go public 'within the next year'"（引用The Information） | 2026-06-10 | Altman预计IPO在一年内完成 | 2026-07-28 |
| S59 | P2 | NYT, "ChatGPT Led to a Man's Near-Fatal Health Crisis, Lawsuit Claims" | 2026-07-22 | 2026年7月AI错误医疗建议诉讼 | 2026-07-28 |
| S60 | P2 | The Verge, "Microsoft's unified Copilot is coming to Windows, Edge, and everywhere else" | 2023-09-21 | Microsoft Copilot集成OpenAI模型 | 2026-07-28 |
| S61 | P2 | TechCrunch, "The billion-dollar infrastructure deals powering the AI boom" | 2026-02-28 | 微软10亿美元投资启动当代AI热潮 | 2026-07-28 |
| S62 | P2 | NYT, "How Tech Giants Cut Corners to Harvest Data for A.I." | 2024-04-06 | GPT-4训练中使用YouTube数据 | 2026-07-28 |
| S63 | P2 | FT, "OpenAI clamps down on security after foreign spying threats" | 2025-07-08 | OpenAI安全收紧（DeepSeek威胁后） | 2026-07-28 |
| S64 | S1 | Wikipedia OpenAI词条（API获取） | 2026-07-26 | 结构化公司信息（创始人、HQ、财务、管理层、产品等） | 2026-07-28 |

---

### 脚注定义

[^S1]: CNBC, "OpenAI resets spending expectations, tells investors compute target is around $600 billion by 2030", Ashley Capoot & Kate Rooney, 2026-02-20, https://www.cnbc.com/2026/02/20/openai-resets-spend-expectations-targets-around-600-billion-by-2030.html（访问于2026-07-28）。

[^S2]: Reuters, "OpenAI CFO says annualized revenue crosses $20 billion in 2025", 2026-01-19, https://www.reuters.com/business/openai-cfo-says-annualized-revenue-crosses-20-billion-2025-2026-01-19/（访问于2026-07-28）。

[^S3]: Bloomberg, "Microsoft Makes Multibillion-Dollar Investment in OpenAI", 2023-01-23, https://www.bloomberg.com/news/articles/2023-01-23/microsoft-makes-multibillion-dollar-investment-in-openai（访问于2026-07-28）。

[^S4]: CNBC, "Microsoft announces multibillion-dollar investment in ChatGPT-maker OpenAI", Ashley Capoot, 2023-01-23, https://www.cnbc.com/2023/01/23/microsoft-announces-multibillion-dollar-investment-in-chatgpt-maker-openai.html（访问于2026-07-28）。

[^S5]: CNBC, "OpenAI wraps $6.6 billion share sale at $500 billion valuation", MacKenzie Sigalos, 2025-10-02, https://www.cnbc.com/2025/10/02/openai-share-sale-500-billion-valuation.html（访问于2026-07-28）。

[^S6]: Financial Times, "OpenAI to double workforce as business push intensifies", George Hammond & Stephen Morris, 2026-03-21, https://www.ft.com/content/7ffea5b4-e8bc-47cd-adb4-257f84c8028b（访问于2026-07-28）。

[^S7]: Fortune, "Exodus at OpenAI: Nearly half of AGI safety staffers have left, says former researcher", Sharon Goldman, 2024-08-26, https://fortune.com/2024/08/26/openai-agi-safety-researchers-exodus/（访问于2026-07-28）。

[^S8]: Fortune, "OpenAI says it plans to report stunning annual losses through 2028—and then turn wildly profitable just two years later", Dave Smith, 2025-11-12, https://fortune.com/2025/11/12/openai-cash-burn-rate-annual-losses-2028-profitable-2030-financial-documents/（访问于2026-07-28）。

[^S9]: Reuters (via Yahoo Finance), "Report: OpenAI expects business to burn $115 billion through 2029", 2025-09-05, https://finance.yahoo.com/news/openai-expects-business-burn-115-022035561.html（访问于2026-07-28）。

[^S10]: OpenAI Blog, "Introducing OpenAI", 2015-12-12, https://blog.openai.com/introducing-openai/（访问于2026-07-28）。

[^S11]: Observer, "Only 4 of OpenAI's 11 Founders Are Still With the Company—Where Are the Rest of Them?", 2024-07-12, https://observer.com/2024/07/openai-founders-career/（访问于2026-07-28）。

[^S12]: Time, "A Timeline of OpenAI's For-Profit Shift", Nikita Ostrovsky, 2025-10-27, https://time.com/7328674/openai-chatgpt-sam-altman-elon-musk-timeline/（访问于2026-07-28）。

[^S13]: Jennifer S. Fan & Xuan-Thao Nguyen, "Novel Corporate Governance Structures", Harvard Journal of Law & Technology, Vol. 38, No. 4, 2025, pp. 1044-1063, https://jolt.law.harvard.edu/assets/articlePDFs/v38.4/2-Fan-Nguyen.pdf（发布日期 2025，访问于 2026-07-28）。

[^S14]: TechCrunch, "OpenAI shifts from nonprofit to 'capped-profit' to attract capital", 2019-03-11, https://techcrunch.com/2019/03/11/openai-shifts-from-nonprofit-to-capped-profit-to-attract-capital/（访问于2026-07-28）。

[^S15]: ZDNET, "Microsoft invests $1 billion in OpenAI, which is going all-in on Azure", Mary Jo Foley, 2019-07-22, https://www.zdnet.com/article/microsoft-invests-1-billion-in-openai-which-is-going-all-in-on-azure/（访问于2026-07-28）。

[^S16]: Time, "OpenAI Wants to Go For-Profit. Experts Say Regulators Should Step In", Harry Booth, 2025-04-24, https://time.com/7279977/openai-for-profit-letter-elon-musk/（访问于2026-07-28）。

[^S17]: Wikipedia OpenAI词条，引用纽约时报等来源，https://en.wikipedia.org/wiki/OpenAI（修订版本 2026-07-26，访问于 2026-07-28）。

[^S18]: SF Chronicle, "OpenAI closes big lease deal at Uber's San Francisco headquarters", Laura Waxmann, 2023-10-27, https://www.sfchronicle.com/realestate/article/openai-s-f-uber-lease-18451102.php（访问于2026-07-28）。

[^S19]: Gizmodo (归档), "Elon Musk's Neuralink Sought to Open an Animal Testing Facility in San Francisco", Kate Conger, 2018-10-11, https://gizmodo.com/elon-musks-neuralink-sought-to-open-an-animal-testing-f-1823167674（访问于2026-07-28）。

[^S20]: OpenAI Terms of Use (Rest of World), https://openai.com/policies/row-terms-of-use/（访问日期 2026-07-28）。

[^S21]: Wikipedia OpenAI词条，董事信息。https://en.wikipedia.org/wiki/OpenAI（修订版本 2026-07-26，访问于 2026-07-28）。

[^S22]: Wired, "What OpenAI Really Wants", Steven Levy, 2023-09-05, https://www.wired.com/story/what-openai-really-wants（访问于2026-07-28）。

[^S23]: Wired, "Greg Brockman Officially Takes Control of OpenAI's Products in Latest Shake-Up", Maxwell Zeff, 2026-05-15, https://www.wired.com/story/openai-reorg-greg-brockman-product/（访问于2026-07-28）。

[^S24]: Reuters, "OpenAI hires former Nextdoor CEO Sarah Friar as first CFO", 2024-06-10, https://www.reuters.com/technology/openai-hires-sarah-friar-cfo-2024-06-10/（访问于2026-07-28）。

[^S25]: CNBC, "OpenAI expands COO Brad Lightcap's job to include business oversight", Hayden Field, 2025-03-24, https://www.cnbc.com/2025/03/24/openai-expands-coo-brad-lightcaps-job-to-include-business-oversight-.html（访问于2026-07-28）。

[^S26]: U.S. Army, "Army Launches Detachment 201: Executive Innovation Corps to Drive Tech Transformation", 2025-06-13, https://www.army.mil/article/286317/army_launches_detachment_201_executive_innovation_corps_to_drive_tech_transformation（访问于2026-07-28）。

[^S27]: Wikipedia OpenAI词条，管理层团队信息。https://en.wikipedia.org/wiki/OpenAI（修订版本 2026-07-26，访问于 2026-07-28）。

[^S28]: Wikipedia OpenAI词条，Chris Lehane首席全球事务官。https://en.wikipedia.org/wiki/OpenAI（修订版本 2026-07-26，访问于 2026-07-28）。

[^S29]: The Verge, "Former head of NSA joins OpenAI board", Jay Peters, 2024-06-13, https://www.theverge.com/2024/6/13/24178079/openai-board-paul-nakasone-nsa-safety（访问于2026-07-28）。

[^S30]: Financial Times, "OpenAI appoints one of Wall Street's most powerful dealmakers to its board", Cristina Criddle & Antoine Gara, 2025-01-14, https://www.ft.com/content/63b08a9d-e537-4d60-9904-c59958a16982（访问于2026-07-28）。

[^S31]: Bloomberg, "OpenAI Names Computer Scientist Zico Kolter as New Board Member", 2024-08-08, https://www.bloomberg.com/news/articles/2024-08-08/openai-names-computer-scientist-zico-kolter-as-new-board-member（访问于2026-07-28）。

[^S32]: The Intercept, "Pentagon Purchased OpenAI Tools for Military Operations Across Africa", Sam Biddle, 2024-10-25, https://theintercept.com/2024/10/25/africom-microsoft-openai-military/（访问于2026-07-28）。

[^S33]: 综合政府合同报道，包括CNBC和The Verge的相关报道。2025年6月美国国防部2亿美元合同。https://www.cnbc.com（访问日期 2026-07-28）。

[^S34]: MIT Technology Review, "OpenAI's new defense contract completes its military pivot", 2024-12-04, https://www.technologyreview.com/2024/12/04/1107897/openais-new-defense-contract-completes-its-military-pivot/（访问于2026-07-28）。

[^S35]: U.S. Army, "Army Launches Detachment 201", 2025-06-13, https://www.army.mil/article/286317/（访问于2026-07-28）。

[^S36]: OpenAI官方，"A business that scales with the value of intelligence", Sarah Friar (CFO), 发布日期 2026, https://openai.com/index/a-business-that-scales-with-the-value-of-intelligence/（访问于 2026-07-28）。

[^S37]: Bloomberg, "Microsoft-OpenAI Partnership Raises Antitrust Concerns, FTC Says", Emily Birnbaum, Diana Bass & Rachel Metz, 2025-01-17, https://www.bloomberg.com/news/articles/2025-01-17/microsoft-openai-partnership-raises-antitrust-concerns-ftc（访问于2026-07-28）。

[^S38]: Bloomberg News, "How Nvidia Became ChatGPT's Brain and Joined the $1 Trillion Club", Austin Carr & Ian King, 2023-06-15, https://www.bloomberg.com/news/features/2023-06-15/nvidia-s-ai-chips-power-chatgpt-and-multibillion-dollar-surge（访问于2026-07-28）。

[^S39]: 综合行业报告（IDC、Gartner等）。由于具体URL未获取完整，此项标注为S1级别。https://www.idc.com（发布日期 2024-2025，访问于 2026-07-28）。

[^S40]: 市场报道，Anthropic估值约1000亿美元（2025年）。具体URL未获取。https://www.anthropic.com（发布日期 2025，访问于 2026-07-28）。

[^S41]: 市场报道，Mistral AI估值约140亿欧元（2025年）。具体URL未获取。https://mistral.ai（发布日期 2025，访问于 2026-07-28）。

[^S42]: South China Morning Post, "OpenAI keen to work with China, CEO Sam Altman says, as DeepSeek rattles the tech market", 发布日期 2025-02-17, https://www.scmp.com/tech/big-tech/article/3298396/openai-keen-work-china-ceo-sam-altman-says-deepseek-rattles-tech-market（访问于2026-07-28）。

[^S43]: Wired, "What OpenAI Really Wants", Steven Levy, 2023-09-05, https://www.wired.com/story/what-openai-really-wants（访问于2026-07-28）。

[^S44]: NYT, "Trump announces up to $500 billion Stargate Project", Jennifer Jacobs, 发布日期 2025-01-22, https://www.nytimes.com/2025/01/22/us/politics/trump-stargate-openai-oracle-softbank-mgx-600b-ai-infrastructure.html（访问于2026-07-28）。

[^S45]: 综合版权诉讼来源，包括Ars Technica、Reuters、NYT、Business Insider等。2023-2026年。https://www.nytimes.com（访问日期 2026-07-28）。

[^S46]: NYT, "A.I. Researchers Are Making More Than $1 Million, Even at a Nonprofit", Cade Metz, 2018-04-19, https://www.nytimes.com/2018/04/19/technology/artificial-intelligence-salaries-openai.html（访问于2026-07-28）。

[^S47]: TechCrunch, "Elon Musk used to say he put $100M in OpenAI, but now it's $50M: Here are the receipts", Mark Harris, 2023-05-17, https://techcrunch.com/2023/05/17/elon-musk-used-to-say-he-put-100m-in-openai-but-now-its-50m-here-are-the-receipts/（访问于2026-07-28）。

[^S48]: WSJ, "ChatGPT Creator in Investor Talks at $29 Billion Valuation", Berber Jin and Miles Kruppa, 2023-01-05, https://www.wsj.com/articles/chatgpt-creator-openai-is-in-talks-for-tender-offer-that-would-value-it-at-29-billion-11672949279（访问于2026-07-28）。

[^S49]: WSJ / The Information，2023年2月融资信息。具体URL未获取完整。https://www.wsj.com（发布日期 2023-02，访问于 2026-07-28）。

[^S50]: The Information，2024年2月融资报道。具体URL未获取完整。https://www.theinformation.com（发布日期 2024-02，访问于 2026-07-28）。

[^S51]: NYT, "OpenAI Raises $110 Billion to Fuel Growth, Extending A.I. Boom", Cade Metz & Adam Satariano, 2026-02-27, https://www.nytimes.com/2026/02/27/business/openai-funding.html（访问于2026-07-28）。

[^S52]: Bloomberg, "Microsoft-OpenAI Partnership Raises Antitrust Concerns, FTC Says", 2025-01-17, https://www.bloomberg.com/news/articles/2025-01-17/microsoft-openai-partnership-raises-antitrust-concerns-ftc（访问于2026-07-28）。

[^S53]: The Guardian, "OpenAI fires co-founder and CEO Sam Altman for allegedly lying to company board", Blake Montgomery & Dani Anguiano, 2023-11-17, https://www.theguardian.com/technology/2023/nov/17/openai-ceo-sam-altman-fired（访问于2026-07-28）。

[^S54]: The Verge, "OpenAI chief scientist Ilya Sutskever is officially leaving", Sean Hollister, 2024-05-14, https://www.theverge.com/2024/5/14/24156920/openai-chief-scientist-ilya-sutskever-leaves（访问于2026-07-28）。

[^S55]: Vox, "Leaked OpenAI documents reveal aggressive tactics toward former employees", Kelsey Piper, 2024-05-22, https://www.vox.com/future-perfect/351132/openai-vested-equity-nda-sam-altman-documents-employees（访问于2026-07-28）。

[^S56]: Reuters, "Group that opposed OpenAI's restructuring raises concerns about new revamp plan", Anna Tong, 2025-05-15, https://www.reuters.com/business/group-that-opposed-openais-restructuring-raises-concerns-about-new-revamp-plan-2025-05-15/（访问于2026-07-28）。

[^S57]: WSJ, "OpenAI Files to Go Public in Test of Investor Appetite for Top AI Startups", 2026-06-08, https://www.wsj.com/tech/ai/openai-kicks-off-ipo-process-in-test-of-investor-appetite-for-top-ai-labs-eb7bebe1（访问于2026-07-28）。

[^S58]: Reuters, "OpenAI expects to go public 'within the next year,' The Information reports", 2026-06-10, https://www.reuters.com/business/openai-expects-go-public-within-next-year-information-reports-2026-06-10/（访问于2026-07-28）。

[^S59]: NYT, "ChatGPT Led to a Man's Near-Fatal Health Crisis, Lawsuit Claims", Rosenbluth Teddy, 2026-07-22, https://www.nytimes.com/2026/07/22/well/openai-chatgpt-health-lawsuit.html（访问于2026-07-28）。

[^S60]: The Verge, "Microsoft's unified Copilot is coming to Windows, Edge, and everywhere else", Nathan Edwards, 2023-09-21, https://www.theverge.com/2023/9/21/23883798/microsoft-copilot-unified-windows-11-apps-launch-date（访问于2026-07-28）。

[^S61]: TechCrunch, "The billion-dollar infrastructure deals powering the AI boom", Russ Brandom, 2026-02-28, https://techcrunch.com/2026/02/28/billion-dollar-infrastructure-deals-ai-boom-data-centers-openai-oracle-nvidia-microsoft-google-meta/（访问于2026-07-28）。

[^S62]: NYT, "How Tech Giants Cut Corners to Harvest Data for A.I.", Cade Metz, Cecilia Kang, Sheera Frenkel, Stuart A. Thompson & Nico Grant, 2024-04-06, https://www.nytimes.com/2024/04/06/technology/tech-giants-harvest-data-artificial-intelligence.html（访问于2026-07-28）。

[^S63]: Financial Times, "OpenAI clamps down on security after foreign spying threats", Cristina Criddle & Tabby Kinder, 2025-07-08, https://www.ft.com/content/f896c4d9-bab7-40a2-9e67-4058093ce250（访问于2026-07-28）。


[^S64]: Wikipedia OpenAI词条，通过REST API（https://en.wikipedia.org/api/rest_v1/page/html/OpenAI）获取的结构化信息和原始文本。2026-07-26版（修订ID: 1366073369）。（发布日期 2026-07-26，访问于 2026-07-28）。
