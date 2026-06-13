# 操作日志

> 追加记录。每条以 `## [YYYY-MM-DD] <操作类型> | <标题>` 开头，便于 Unix 工具解析。

---

## [2026-06-10] init | 知识库初始化

- 依据 llm-wiki.md 的方法论初始化 vault 目录结构
- 创建目录：`raw/articles/`、`raw/assets/`、`wiki/entities/`、`wiki/concepts/`、`wiki/sources/`、`wiki/synthesis/`
- 创建 `wiki/index.md`（主题索引）
- 创建 `wiki/log.md`（操作日志）
- 更新 `CLAUDE.md`，明确 index.md 的导航作用和 log.md 的格式约定
- 当前页面数：6（含模板页）
- 源文献数：0

## [2026-06-10] ingest | 批量入库：四本核心米德研究文献

入库了以下四本英文核心文献的源摘要页：

1. [[sources/Huebner_Reintroducing_Mead]] — Huebner (2022) *Reintroducing George Herbert Mead*
2. [[sources/Joas_Contemporary_Re-examination]] — Joas (1985) *G. H. Mead: A Contemporary Re-examination of His Thought*
3. [[sources/Lewis_Smith_American_Sociology_Pragmatism]] — Lewis & Smith (1980) *American Sociology and Pragmatism*
4. [[sources/Joas_Pragmatism_Social_Theory]] — Joas (1993) *Pragmatism and Social Theory*

四本著作覆盖的时间跨度 1980–2022，构成了米德研究从 philological 重构到当代应用的核心脉络。

- 已更新：`wiki/index.md`（源文献表）
- 待提取：concepts（实践的主体间性、情境中的创造性、社会实在论 vs. 方法论唯名论、具身社会行动等）
- 待提取：entities（Huebner、Joas、Lewis & Smith、Mead）

## [2026-06-10] ingest | 入库九篇文献：中文米德研究 & 相关英文补充文献

入库了以下九篇文献的源摘要页，涵盖中文米德研究核心论文与相关英文文献补充：

**中文文献（6篇）**：
1. [[sources/陈亚军_心灵存在何以可能]] — 杜威-米德心灵发生学，自然发生+社会发生两条线索
2. [[sources/林远泽_姿态符号角色互动]] — 从沟通行动理论重构姿态-符号-角色承担 【待补读】
3. [[sources/王振林_米德的符号互动论解义]] — "符号互动论"概念澄清，区分米德与 Blumer 【待补读】
4. [[sources/冯月季_符号自我]] — 符号自我对社群主义/新自由主义自我观的修正 【待补读】
5. [[sources/冯月季_论米德对黑格尔自反性内涵的阐释与批判]] — 黑格尔自反性→米德社会行为主义改造 【待补读】
6. [[sources/何静_心智与符号的具身性根基]] — 米德符号互动论与 4E 认知科学对话 【待补读】

**英文文献（3篇）**：
7. [[sources/Nungesser_Social_Evolution_Perspective-taking]] — 米德角色承担 + Tomasello 比较发展心理学
8. [[sources/Wiley_Semiotic_Self]] — 符号自我理论：I-you-me 三元对话结构
9. [[sources/Cossu_Fontdevila_Interpretive_Sociology_Semiotic_Imagination]] — 解释社会学与符号学的系统对话

**注意事项**：
- 中文文献中除陈亚军篇外，其余5篇 OCR 文本混乱或仅凭题目推断，已在文末标注【待补读】，建议后续获取清晰原文后补充完善。
- 已更新：`wiki/index.md`（源文献表，现共13条记录）
- 待提取概念：心灵发生学、姿态-符号-角色承担连续统、符号自我、自反性、具身性根基、视角承担的社会演化、符号学想象
- 待提取实体：陈亚军、林远泽、王振林、冯月季、何静、Nungesser、Wiley、Cossu、Fontdevila

## [2026-06-10] create | 创建实体页和概念页：Mead 研究核心人物与概念

**实体页（4个）**：
1. [[George_Herbert_Mead]] — 全名、生卒、教育脉络（Oberlin → Harvard → Leipzig → Berlin）、职业生涯（Michigan → Chicago）、核心著作、社会改革面向（Hull House、劳工、妇女投票权、一战等）、学术影响维度、关键概念索引。
2. [[Hans_Joas]] — 1948年生，德国社会理论家。"实践的主体间性"与"情境中的创造性"提出者。对 Blumer 和 Habermas 的双向批判。主要著作完整列表。
3. [[Herbert_Blumer]] — 符号互动论命名者（1938），三前提的系统化者。与 Mead 的关系及 Joas 批评。方法论贡献。
4. [[Huebner_Daniel_R]] — *Becoming Mead* 作者，知识社会学方法应用于 Mead 研究。重新发现社会改革面向。MSS Definitive Edition 合编者。

**概念页（4个）**：
1. [[符号互动论]] — 三前提、人物谱系、Joas 系统批评（被遗漏的五个维度）、微观-宏观张力。
2. [[主体间性]] — "实践的主体间性"三层展开、概念史谱系（Feuerbach→Hegel→Husserl→Mead→Habermas）、与 Buber 的对比。
3. [[主我与客我]] — I-Me 区分与内部对话结构、"概化他人"、与 Freud/James/Cooley 的对比。
4. [[实用主义-情境中的创造性]] — 对理性选择与规范主义双批判、四重哲学基础（Peirce/James/Dewey/Mead）、四个核心命题的系统展开。

- 所有页面以中文撰写，标题保留中英文对照，tags 用英文。

## [2026-06-12] ingest | 通读重写 Huebner *Reintroducing George Herbert Mead*（2022）

**操作说明**：全书通读后，按照 CLAUDE.md 入库规范全面重写此前速读创建的源摘要页，并提取 Huebner 特有的实体、概念和跨书关联。

### 源摘要页重写
1. **[[sources/Huebner_Reintroducing_Mead]]**：全面重写。新增：四章逐章论证重构（含各章内部逻辑步骤）、显性+隐性论敌分析表、当代对话（Tomasello/McNeill/Sullivan/Faris/Taft/Boggs）、局限声明(5条)、引用标注(10条)、跨书关联对比表(8篇文献)。

### 新实体页（6个）
2. **[[Jane_Addams]]** — Hull House 创始人、女性主义实用主义者、米德芝加哥改革的核心伙伴。"民主之弊的解决是更多民主"。
3. **[[Grace_Lee_Boggs]]** — 华裔活动家，1945年第一部米德哲学整体性专著作者。米德影响下的"对话作为革命"理念。
4. **[[Ellsworth_Faris]]** — 米德学生+同事，刚果传教士目击殖民暴力。米德社会心理学制度化的关键人物，批判本能理论的种族主义倾向。
5. **[[Jessie_Taft]]** — 米德博士生，功能性社会工作创始人。1916年*The Woman Movement*：女性自我与公共生活的脱节、社会运动作为社会自我意识的唤醒。
6. **[[Charles_Morris]]** — MSS 编纂者。编辑选择系统性地塑造了米德接受史。现代符号学奠基人（语形学/语义学/语用学三分）。

### 新概念页（4个）
7. **[[敌意理论]]** — Huebner 系统恢复的米德维度：敌意作为社会分界的机制（非简单攻击本能）、民族感 vs 民族心、惩罚正义的社会心理、民主理论对敌意的制度化转化。
8. **[[民主作为制度化的革命]]** — Huebner 第3章核心论题：民主宪政将革命"制度化"（定期选举/权力制衡/修宪）、角色承担作为民主机制、认识论正当性（不仅是道德上的）。
9. **[[米德的制度论]]** — Huebner 的制度论重建：制度作为"相同反应"、作为符号介导的长期关系媒介、祭坛价值（社会排他维持机制）、宗教与经济的普遍化趋势。
10. **[[自然的社会性]]** — 第4章主题：视角的客观实在性（Whitehead+Einstein）、有机体-环境互构（牛与草的范例、无花果-黄蜂共生）、人类角色承担扩展到自然领域、"生态自我"。

### 跨书综合笔记（1个）
11. **[[synthesis/MSS编纂问题综合]]** — 跨五位作者（Huebner/Joas/Lewis & Smith/林远泽/王振林）的综合：MSS编纂过程（文本来源/编辑干预）、接受史后果（学科分割/微观化/Blumer路径依赖）、各文献论点对比。

### 已有概念页更新（2个）
12. **[[主我与客我]]** — 补充 Huebner 对 I/Me 的解读：自我多重性与社会病理（病理性解离 = 病态社会的信号）、概化他人的分层扩展、对立消解（个体 vs 社会的常识是米德论证要拆除的对象）、Collins 交叉性理论的连接。
13. **[[符号互动论]]** — 补充 Huebner 对"符号互动论"标签的修正：已遗漏米德的制度论、敌意理论、自然哲学、民主理论四个维度。

### 跨书关联（新增三本及以上交叉议题）
- Huebner 第3章敌意理论 + Joas 的微观-宏观分析 + Faris 的殖民暴力见证 → 敌意作为微观-宏观连接机制
- Huebner 第1章改革实践 + Addams Hull House + Taft 女性运动 + Boggs 对话行动主义 → "芝加哥-实用主义-改革者"网络
- Huebner 第4章自然的社会性 + Act/Present 的客观相对主义 + 当代环境研究 → 生态自我

- 当前 wiki 统计：源文献 21 篇（1篇重写）、实体 10 个（6新增）、概念 12 个（4新增+2更新）、综合 5 个（1新增）
- 已更新：`wiki/index.md`（概念表4条、实体表4条）
- 当前 wiki 总页数：实体4 / 概念4 / 源文献13 / 综合0 = 21页

## [2026-06-10] translate | 三篇源文献摘要转中文

将以下三篇原为英文的源文献摘要页转为全中文正文：

1. [[sources/Nungesser_Social_Evolution_Perspective-taking]] — 视角承担的社会演化
2. [[sources/Wiley_Semiotic_Self]] — 符号自我
3. [[sources/Cossu_Fontdevila_Interpretive_Sociology_Semiotic_Imagination]] — 解释社会学与符号学想象

至此，全部 21 个 wiki 页面正文均为中文（关键术语首次出现时保留英文注释，tags 标签转中文）。

## [2026-06-10] cp | 全部 35 份 PDF 从 D:/ssx/哲学学习/mead/ 复制到 raw/articles/

- 包含 Mead 原著（MSS, Philosophy of the Act, Philosophy of the Present 等）、二手文献（Joas, Blumer, Huebner 等）、中文论文
- 知识库现为自包含状态，不再依赖外部路径
- `raw/articles/` 下共 35 个 .pdf 文件

## [2026-06-10] ingest | 深读米德三部原典（MSS / Present / Act）

基于原始文本提取文件（mead_extracts），对 Mead 三部核心著作进行了系统的原典精读和知识库扩充：

**第一步：Mind, Self, and Society (Definitive Edition)**
- 精读范围：Morris 导言全篇、Part I（社会行为主义，Ch. 1-6）、Part II（心灵，Ch. 7-17，包括姿态→有意味的符号→意义→反思性智力）、Part III（自我，Ch. 18-29，包括自我作为客体、游戏/竞技/概化他人、I-Me）
- 扩充页面：
  - [[George_Herbert_Mead]]（实体页）——新增方法论"社会行为主义"四要点、意义三元结构完整阐述、反思性智力定义、反身性概念、社会哲学/民主理想
  - [[符号互动论]]（概念页）——新增 MSS 原典论证链条、意义三元结构、社会行为主义 vs. Watson 行为主义对比表、姿态语言学基础（Ch. 7-9）、反思性智力的清晰界限
  - [[主我与客我]]（概念页）——新增 I-Me 的时间维度（CNS 延迟反应）、概化他人的无生命延伸、多重人格正常性与统一性机制、社会变革机制、与其他理论的扩展对比表

**第二步：The Philosophy of the Present**
- 精读范围：Murphy 导言、Ch. I-IV、补充论文概要
- 新增概念页：[[当下的哲学]]
  - 核心概念：当下作为实在的场所、涌现与过去重构、"过去从我们身后涌现"、社会性（sociality）作为同时存在于多个系统的能力
  - 将相对论物理纳入角色承担的解释框架
  - 物理事物的社会起源（操控域、阻力经验）
  - 心灵作为演化社会性的顶点

**第三步：The Philosophy of the Act**
- 精读范围：Morris 导言全文（第一部分）、部分正文论文
- 新增概念页：[[行动哲学]]
  - 四阶段模型：冲动 → 知觉 → 操控 → 完成
  - 社会行动作为基本单元
  - 知觉对象 vs. 科学对象的关系
  - 各哲学分支在行动结构中的定位
  - 操控域与客观相对主义

**页面统计**：
- 更新：实体1 / 概念2（共3页）
- 新增：概念2（当下的哲学、行动哲学）
- 当前 wiki 总页数：实体4 / 概念6 / 源文献13 / 综合0 = 23页

## [2026-06-10] cp | 全部 35 份 PDF 从 D:/ssx/哲学学习/mead/ 复制到 raw/articles/

## [2026-06-10] deepread | Present 补充论文 V + Act 核心章节 + 新建概念两页

**精读范围**：

1. *The Philosophy of the Present*, Supplement V: "The Genesis of the Self and Social Control" (pp. 176-195)
   - 自我在脊椎动物—昆虫社会对比中的涌现机制
   - 皮质作为社会器官——角色承担的神经基础
   - 游戏-竞技-概化他人的单篇最浓缩前身版本
   - 社会控制作为社会对象的自我意识控制
   - 现代民主与国联的政治哲学延伸

2. *The Philosophy of the Act*, Morris 导言（四阶段模型、知觉/科学对象关系）、Essay I（冲动→知觉→操控→完成完整阐述）、Essay XXI: The Process of Mind in Nature（心身问题的系统性分析）、Categorial Fragments: Universals and Particulars / Passage / Emergence / Perspectives / Causality（范畴分析的碎片记录）

3. Present Supplement II-III（操控域、物理事物与科学对象的关系）

**新建概念页**：

1. [[操控域]]——实在性的锚点：距离经验 vs 接触经验、操控域作为行动检验阶段、阻力经验作为物理事物客观性的来源、与 Whitehead/Alexander 的对比。
2. [[客观相对主义]]——性质在关系中客观存在（非主观投影）：视角的客观实在性、知觉对象与科学对象的分化与统一、心身问题的 Mead 式解决、跨书关联 Present/Act/MSS。

**跨书关联**：
- 操控域：Present Supplement II（物理事物）→ Act Essay I（四阶段中操控作为检验）→ MSS（接触经验与社会共享）
- 客观相对主义：Present Supplement IV（视角的客观实在性）→ Act Essay I/XXI（知觉对象-科学对象关系）→ MSS Ch. 11（意义三元结构作为客观相对的社会理论基础）

**页面统计**：
- 新增：概念2（操控域、客观相对主义）
- 更新：index.md（概念表+2条）
- 当前 wiki 总页数：实体4 / 概念8 / 源文献13 / 综合0 = 25页

## [2026-06-10] create | 源文献摘要页两页 + 综合页两页

**源文献摘要页**（按新入库格式——核心问题、论证结构、论敌、引用、局限）：

1. [[sources/The Philosophy of the Present]] — 时间哲学、涌现与社会性、客观相对主义。显性论敌：机械决定论、主观唯心论、Lovejoy 的二元论、Bridgman 的操作主义。共六组论敌全部标注。页码索引见文献页末尾。
2. [[sources/The Philosophy of the Act]] — 行动四阶段模型、心身问题系统解决（Essay XXI）、知觉对象vs科学对象。显性论敌：笛卡尔二元论、洛克第二性质理论、Watson 行为主义、机械论还原论。含完整的主要章节页码索引。

**综合页（三本书以上同题）**：

1. [[synthesis/操控域与实在性]] — 跨 MSS/Present/Act 的系统分析。含：三书各自的论述、相同/分歧/继承/超越四维比较、与 Whitehead/Dewey/Heidegger/Merleau-Ponty/Putnam 的对比表、四条未解决的问题。
2. [[synthesis/客观相对主义]] — 跨 MSS/Present/Act 的系统分析。含：三书各自的论述、四维比较、与 Whitehead/Alexander 的完整对照表、当代回声（Putnam 内在实在论、Noë 感觉运动理论）、三条未解决的问题。

**页面统计**：
- 新增：源文献2 + 综合2 = 4页
- 更新：index.md（源文献+2、综合+2）
- 当前 wiki 总页数：实体4 / 概念8 / 源文献15 / 综合2 = **29页**

## [2026-06-10] update | 全部 15 篇源文献摘要页添加核心问答速览卡片

- 在所有 15 篇 `wiki/sources/` 页面的引言与正文之间插入 `[!warning]` callout（Obsidian 淡黄色渲染）
- 每张卡片包含四项：**问题 / 问题 / 方法 / 局限**，一页即可速览全文核心论证结构
- 受影响页面：Huebner、Joas×2、Lewis & Smith、陈亚军、林远泽、王振林、冯月季×2、何静、Nungesser、Wiley、Cossu & Fontdevila、Present、Act
- 追加：`wiki/log.md`

## [2026-06-10] create | [[synthesis/米德原典思想体系]]——完全基于原典的思想综合

- 创建综合页 [[synthesis/米德原典思想体系]]，完全基于 Mead 本人著作（MSS/Present/Act/1912 & 1913 论文），不引用任何二手文献
- 系统梳理了米德的十二个思想板块：社会行为主义方法论、物理/社会对象的平行构造、姿态与语言理论、"I-Me"自我理论、反思性智力、时间/涌现/社会性形而上学、行动四阶段模型、知觉对象与科学对象、客观相对主义、社会哲学
- 每一论断均标注原典出处
- 先对所有米德原典 PDF 进行了可读性检测 —— 9个文件全部可读，无一需剔除
- 已更新：`wiki/index.md`（综合表 +1）

## [2026-06-11] ingest | 入库两篇 P0 期刊论文——Mead 1912 & 1913

基于 `raw/articles/` 中的干净 `.md` 版本，分别创建了 Mead 1912 和 1913 两篇期刊论文的源摘要页：

**1. [[sources/Mechanism_of_Social_Consciousness_1912]]** — Mead 1912 年论文
- 全文论证结构拆解（四个部分）：物理对象的构造 → 社会对象的平行构造 → 自我的构造与 I 的认识论地位 → 社会意识的社会组织
- 覆盖了原文中此前遗漏的环节：身体以环境对象为模型（第 45-47 段）、"部分自我"先于统一自我、聋哑人手势的补充论证
- 列出六组论敌（显性：经验主义感觉材料论、内省主义、笛卡尔自我实体；隐性：传统模仿理论、James 的"思想者"）
- 六条局限性声明，特别强调"功能同一性"的技术困难
- 完整跨书关联：与 MSS（扩展关系）、Act（知觉作为坍塌行动的展开）、Present（物理事物社会起源）
- 历史地位总结：Mead 思想从 1912 年进入理论生产的黄金期

**2. [[sources/Social_Self_1913]]** — Mead 1913 年论文
- 全文论证结构拆解（四个部分）：I/Me 内省现象学分析 → 伴随意识问题 → 自我反思的社会机制 → 自我重建的伦理维度
- 覆盖了此前遗漏的环节："Me"的质料（"If the I speaks, the me hears"）、Mead 对 Baldwin/Royce/Cooley 的继承关系、原稿"pluming"一词
- 论述了本文独有的三个贡献：内省现象学分析、戏剧性→抽象思维的过渡、自我重建伦理理论
- 完整跨书关联：与 1912 论文的深化关系、与 MSS 的关系（MSS 缺少本文的内省分析）

**跨书关联更新**：
- [[sources/MSS]] 跨书关联部分添加 1912/1913 论文链接
- [[sources/The Philosophy of the Present]] 和 [[sources/The Philosophy of the Act]] 添加跨书关联段落（1912 年论文的知觉理论作为它们的理论基础）
- [[entities/George_Herbert_Mead]] 主要著作列表新增两篇论文及其 wiki 页面链接，添加"自我重建"子主题
- [[concepts/主我与客我]] 新增"自我的道德重建（1913 论文补充）"段，补充历时性自我重建维度

**页面统计**：
- 新增：源文献 2 页
- 更新：源文献 3 页（MSS/Present/Act）+ 实体 1 页 + 概念 1 页 + index 页
- 当前 wiki 总页数：实体 4 / 概念 8 / 源文献 18 / 综合 3 = **33 页**

PS：你整理的 md 版本比 PDF 提取更干净，已作为 raw 层原文依据保留在 `raw/articles/` 下。


基于赵月瑟译《心灵、自我与社会》（上海译文出版社，据 Morris 1934 年版翻译），创建了 [[sources/MSS]] 源摘要页。

**入库内容**：
- 以中文译本全文为底本，参照 2015 Definitive Edition 进行版本标注
- 完整四篇42节的论证结构拆解：社会行为主义方法论 → 姿态-表意符号-意义的起源 → I/Me 自我理论 → 社会组织
- 每篇标注显性/隐性论敌：Watson 行为主义、冯特平行论、笛卡尔二元论、Cooley 镜中自我、传统内省心理学、个体主义自我理论等
- 六条局限性声明，特别强调了 MSS 文本来源问题（死后编纂）和 Morris 编辑裁剪问题
- 跨书关联：林远泽（沟通行动理论重构）、王振林（符号互动论解义）、何静（4E 认知科学）、Joas 重释、Huebner 社会改革面向、综合笔记

**版本说明**：
- 此译本与 Definitive Edition（Huebner & Joas 2015）不完全对应。Definitive Edition 的补充部分（如 Huebner 附录关于 Morris 编辑实践的考证）需另外补读
- 当前 wiki 中已有基于 Definitive Edition 原版文本的 [[synthesis/米德原典思想体系]]（含 MSS 原典引用的补充内容）

**页面统计**：
- 新增：源文献1
- 更新：index.md（源文献+1）
- 当前 wiki 总页数：实体4 / 概念8 / 源文献16 / 综合3 = **31页**

## 下一步（建议）

以下 P0-P1 文献尚未入库，可按优先级依次处理：

- **P0**: `Mead-MechanismSocialConsciousness-1912`（可读，40行正文）
- **P0**: `Mead-SocialSelf-1913`（可读，48行正文）
- **P0**: `The Individual and the Social Self`（Mead 未发表手稿，部分可读）
- **P1**: `George Herbert Mead and Human Conduct` (Blumer)（可读，777行正文）
- **P1**: `Reintroducing George Herbert Mead` (Huebner)（可读，734行正文）

建议优先入库1912/1913两篇米德生前发表的期刊论文——它们是 MSS 死后编纂之外的权威文本。
- 当前 wiki 总页数：实体4 / 概念8 / 源文献15 / 综合3 = **30页**

## [2026-06-10] update | [[synthesis/米德原典思想体系]]——补充 *The Individual and the Social Self* 未刊稿

- 将 Miller 编辑的未刊稿 *The Individual and the Social Self*（1982）全本提取并整合进笔记
- 该本包含三部分 Mead 本人材料：1914 年讲稿（补充了"行动三要素"、"知觉作为冲突反应的解决"）、1927 年讲稿（补充了"世界二分法批判"、"手与物理事物概念"的详细论证、自我作为"逻辑结构"的定义）、c.1917 论文"Consciousness, Mind, the Self, and Scientific Objects"（心身问题的谱系学分析）
- 附录"功能同一性"（作者存疑）对 Mead 核心公式"相同反应"的技术性澄清也已纳入
- 更新了笔记中的引用索引部分
- 已更新：`wiki/index.md`（综合表条目不变，笔记内容已扩充）
- 当前 wiki 总页数：实体4 / 概念8 / 源文献15 / 综合3 = **30页**

## [2026-06-12] ingest | 入库《个体与社会自我》（The Individual and the Social Self）

基于 `raw/articles/` 下 PDF 的全文提取（2321 行），创建了 [[sources/Individual_and_Social_Self]] 源摘要页。

**入库内容**：

该书包含三份文本 + 附录：
1. **1914 年讲稿**（pp. 27-105）——早于 MSS 二十年的最早系统课堂记录
   - "行动的第三要素"：有机体内在条件（如饥饿）对刺激的选择性组织
   - 知觉作为冲突反应的解决
   - 语言从姿态中的生长
   - 自我作为"第三人称"的构造
   - 社会制度分析：犯罪的社会性质、艺术家的功能、种族/阶级障碍

2. **1927 年讲稿**（pp. 106-175）——时期接近 MSS 但侧重不同
   - "世界二分法"的历史批判：内/外区分是文艺复兴科学的产物
   - 自我作为"逻辑结构"——群体同一性要求在个体经验中的形式实现
   - **手与物理事物概念**：MSS 中一句话带过的内容在此展开为完整章节
   - 儿童世界的完全社会性（物理世界后于社会世界）

3. **c.1917 论文**"Consciousness, Mind, the Self, and Scientific Objects"（pp. 176-196）
   - 心身问题的**谱系学**溯源：古希腊→笛卡尔→洛克→贝克莱→休谟→康德
   - 诊断：心身鸿沟是文艺复兴科学的切割策略的副产品
   - 解决方案：知觉对象、科学对象、心灵是同一行动过程的不同功能阶段

4. **附录**"Functional Identity of Response" / "Functional Identity of Stimulus"（pp. 197-218，作者存疑）
   - "存在同一性" vs. "功能同一性"的区分
   - "被抑制的回应"作为观念内容的机制

**跨书关联更新**：
- [[sources/MSS]] 跨书关联增加 Individual_and_Social_Self
- [[sources/The Philosophy of the Act]] 跨书关联增加（1927 讲稿→Act 操控域；1914 讲稿→Act 四阶段胚胎）
- [[sources/The Philosophy of the Present]] 跨书关联增加（c.1917 论文作为客观相对主义的认识论论证）
- 此前 [[synthesis/米德原典思想体系]] 已在 6月10日更新中纳入了本书内容，本次新增独立的源文献摘要页

**页面统计**：
- 新增：源文献 1 页
- 更新：源文献 3 页 + index 页
- 当前 wiki 总页数：实体 4 / 概念 8 / 源文献 19 / 综合 3 = **34 页**

P0 三件套全部入库完毕：1912 论文 ✅ → 1913 论文 ✅ → Individual & Social Self ✅。下一步可进入 P1（Blumer 或 Huebner）。

## [2026-06-12] ingest | 入库 Blumer《米德与人类行为》

基于 `raw/articles/` 下 PDF 全文提取（3086 行），创建了 [[sources/Blumer_Mead_Human_Conduct]] 源摘要页。

**入库内容**：

Blumer 晚年遗稿，六章结构：

1. **Introduction**（pp. 13-16）——重申符号互动论三前提的 Mead 原版表述
2. **George Herbert Mead and Human Conduct**（pp. 17-37）——从阻力经验、姿态符号、角色承担到行动建构，将 Mead 从哲学框架转化为社会学分析工具
3. **Objects**（pp. 39-55）——对象的三种类型（物理/社会/抽象）及其社会构造。**核心论点**：社会变迁必然涉及对象的重新定义
4. **The Self**（pp. 57-67）——自我作为"自我指示"的社会机制。I-Me 继续对话作为反思性行动的基础
5. **The Individual Act**（pp. 69-93）——个体行动不是刺激释放，而是通过自我指示建构。**对实验心理学饥饿研究的直接批评**
6. **The Social Act**（pp. 95-129）——"联合行动"的涌现性质。社会结构是模式化的联合行动，而非独立自存

**附录**：Blumer-Miller 通信（pp. 168-206）——实在论 vs 社会建构论的 Mead 解读之争，核心分歧在于"客观相对主义"的含义

**缺陷清单**（入库时已标注）：
- 几乎不涉及 Mead 的时间哲学和客观相对主义
- Joas 的五点批评基本成立
- "意义是由行动者赋予的"有滑向唯心论的危险

**跨书关联更新**：
- [[符号互动论]] 概念页补充 Blumer 原典
- [[Herbert_Blumer]] 实体页补充专著信息
- [[sources/Joas_Contemporary_Re-examination]] 的批评有了可对照的靶子

**页面统计**：
- 新增：源文献 1 页
- 更新：index 表（源文献+1，概念/实体更新）
- 当前 wiki 总页数：实体 4 / 概念 8 / 源文献 20 / 综合 3 = **35 页**

## [2026-06-12] ingest | 入库 Blumer《符号互动论：视角与方法》

基于 `硕士论文/文献转写/` 下的 md 版本，创建 [[sources/Blumer_Symbolic_Interactionism_1969]] 源摘要页。该书 PDF 有密码保护，md 版由你提前准备（1113 行）。

**入库内容**：

该书是已发表论文汇编 + 长篇新写导言。核心章节：

1. **Ch.1 方法论导言**（新写，占全书 1/3）—— 符号互动论的权威表述：
   - **三前提**：意义→社会互动中生成→通过解释过程被运用和修正
   - **六根意象**：人类社会作为行动 / 社会互动作为形成性过程 / 对象世界 / 人作为拥有自我的行动者 / 行动是建构而非释放 / 联合行动的涌现性
   - **方法论批评**：对研究协议、复制、假设检验、操作化四类"伪验证"的系统攻击

2. **Ch.2 Mead 思想的社会学含义**（1966 AJS）—— 与遗稿书互补的精炼版：
   - 自我作为过程而非结构（反对 ego 等同）
   - 行动是建构的，不是释放的
   - 社会互动涵盖全部人际关系类型（非仅互补期望）
   - 对结构概念的去中心化——"社会互动是人与人间的互动，不是角色间的互动"

3. **Ch.3-12** 覆盖态度理论、变量分析批评（Ch.7）、概念问题（Ch.9-10）、大众媒介（Ch.11）、民意调查（Ch.12）

**两本 Blumer 的关系**：
| 维度 | 2004 遗稿 | 1969 本书 |
|------|----------|----------|
| 性质 | 对 Mead 思想的系统诠释 | Blumer 独立建构的社会学框架 |
| 方法 | 逐概念展开（对象/自我/个体行动/社会行动） | 论文汇编 + 方法论导言 |
| 独特价值 | Blumer-Miller 通信（实在论vs建构论） | 三前提和六根意象的权威表述、对操作主义的批评 |
| 对Mead的忠实度 | 较高（附录含 Miller 的实在论立场） | 较低（Blumer 自称"承担全部责任"） |

**页面统计**：
- 新增：源文献 1 页
- 当前 wiki 总页数：实体 4 / 概念 8 / 源文献 21 / 综合 3 = **36 页**

下一个建议：进入 P1 最后一本 Huebner《Reintroducing George Herbert Mead》，或回查已有概念页是否需要更新。

## [2026-06-12] expand | Blumer《符号互动论》全面展开 + 创建比较综合页

通读 `raw/articles/Symbolic Interactionism - Perspective and Method (Herbert Blumer).md` 全书并展开已有源文献页。

**源文献展开** [[sources/Blumer_Symbolic_Interactionism_1969]]：
- 加入各章详细论证（三前提靶子分析、六根意象逐一展开、方法论批判四靶子、态度概念批评、变量分析限制、敏感化概念理论、媒介/民意应用）
- 显性论敌总表（8 组明确点名：Parsons/Lazarsfeld/Watson/Freud/Allport/Homans/本能论/Thomas-Znaniecki）
- 隐性论敌推论（Durkheim/Marx/Weber/Levi-Strauss/Mead部分立场）
- 与 Mead 的六维系统比较：自我/行动/意义/社会理论/方法论/结构——每维有对比表+核心差异分析
- 与后来学者关系（Goffman/Becker/Strauss/Joas/Maines/Stryker/Bourdieu/Giddens）
- Blumer 思想轨迹（1930s→1969 演变）
- Joas 五点批评的可验证性评估：
  - 遗漏进化论 ✅确认遗漏
  - 遗漏历史意识 ✅确认遗漏（仅一句话带过）
  - 遗漏制度分析 ✅确认遗漏（结构作为被挑战对象出现）
  - 遗漏人类需求理论 ✅确认遗漏
  - 遗漏自然与身体 ✅确认遗漏

**综合笔记创建** [[synthesis/布鲁默与米德的比较]]：
- 六个维度系统比较（比源文献页更细致的展开）
- 芝加哥学派第二代关系（Goffman/Becker/Strauss）
- 与 Bourdieu 四维对比（认知主义vs实践感、意识vs误认、权力缺席vs符号暴力、解释vs客观化）
- 与 Giddens 结构化理论对话
- 语言学（Saussure/Austin）和现象学（Schütz/Berger-Luckmann）的平行比较
- 学术界对 Blumer 的三种态度：批评派/辩护派/超越派

**索引更新**：index.md 源文献页和综合笔记描述更新

**页面统计**：
- 扩展：源文献 1 页（全面重写）
- 新增：综合 1 页
- 更新：index.md + log.md
- 当前 wiki 总页数：实体 4 / 概念 8 / 源文献 21 / 综合 4 = **37 页**

## [2026-06-13] update | 正式阅读 Joas 两本 + 补读五篇中文文献预览笔记

**Joas (1985)《当代再审查》**——全文通读后全面重写：
- 新增 Joas 写作动机（Habermas 阴影下的阿基米德点）、一战政治分析、Dilthey-Husserl-Heidegger-Philosophical Anthropology 谱系分析、Dewey-Trotsky 辩论、Joas 原创四局限清单、"实用主义改革者变乌托邦主义者"诊断
- 详见 [[sources/Joas_Contemporary_Re-examination]]

**Joas (1993)《实用主义与社会理论》**——论文集性质确认，补充第一章导论核心论证（situated creativity 概念）

**五篇中文文献补读（文献转写 md 版）**——逐篇核对原文，修正预览笔记的猜测和错误：
1. [[林远泽_姿态符号角色互动]]——补充期刊信息（《哲学分析》2017），新增"德国古典语言哲学传统"回归论、Tugendhat 的同等重要性
2. [[王振林_米德的符号互动论解义]]——**严重错误修正**：原文非批判Blumer之作，是正面阐述Mead体系。补充合作者王松岩。期刊确认2014年《吉林大学学报》
3. [[冯月季_符号自我]]——确认我-你-客体三元结构（非仅I-Me）、补充"向上还原论"概念。**作者机构更正：燕山大学（非厦门大学）**
4. [[冯月季_论米德对黑格尔自反性内涵的阐释与批判]]——四路径系统总结（结语原文精确列表）。**作者机构更正：燕山大学**
5. [[何静_心智与符号的具身性根基]]——**最严重错误修正**：预览版错误套用4E框架，原文无此结构。全面重写为正面阐述米德具身思想

- 页面更新：源文献 7 页（Joas×2 + 中文×5）+ index 页 + log 页
- 当前 wiki 总页数：实体 4 / 概念 8 / 源文献 21 / 综合 4 = **37 页**（未增加页数，内容更新）

## [2026-06-13] create | Hans Joas 综合专辑

基于今日对 Joas 两本核心著作的全文精读，创建 [[synthesis/Hans Joas 综合专辑]]：

**专辑结构**：
1. 思想肖像——在 Habermas 阴影下寻找阿基米德点
2. 核心著作导览——两书九章结构逻辑
3. 三大批判靶子——Blumer（五遗漏表）/ Habermas（语言化缩减）/ 行动理论二元论（理性选择+规范主义）
4. 关键概念谱系——实践的主体间性与情境中的创造性及其在 I-Me 结构中的交汇
5. 全知识库链接索引——两书 + 1实体 + 5概念 + 2综合 + 其他跨书关联
6. Joas 未解决的张力（4条）

- 新增：综合 1 页
- 更新：index.md（综合表 +1 条）
- 当前 wiki 总页数：实体 4 / 概念 8 / 源文献 21 / 综合 5 = **38 页**

## [2026-06-13] expand | Joas《Pragmatism and Social Theory》逐章精读展开

全书九章+结论逐章精读后全面重写 [[sources/Joas_Pragmatism_Social_Theory]]。每章新增：回答问题、核心论证、显性+隐性论敌、自我承认不足。新增跨章主题总结表。

**Joas 自承的最重大问题**：对 John Dewey 的系统性忽视——Mead 在主体间性上比 Dewey 更原创，但若"实践的主体间性"中的"实践"要当真，Dewey 远更为重要的实用主义者。

**Joas 对马克思主义立场的转变**：从"马克思主义只是缺少实用主义元素的补充"到更彻底的批判。

**六阶段德国误解史**：第4章精彩重构——一战前→Scheler/Heidegger隐蔽实用主义→法西斯行动意识形态→流亡知识分子偏见固化→战后→Apel/Habermas 突破。

最严重的个案：年轻的 Jacoby 1909年率先理解实用主义，1912年即转向民族主义立场。

- 更新：源文献 1 页（Joas_Pragmatism_Social_Theory 重写）
- 当前 wiki 总页数：实体 4 / 概念 8 / 源文献 21 / 综合 5 = **38 页**（未增加页数，内容更新）
