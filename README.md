# Kiyotaki–Moore 信贷周期：耐用抵押品、内生信贷限额与资产价格反馈

> **日期 / Date：** 2026-12-12 17:10（Asia/Shanghai）
> **学科 / Field：** 经济学（经济学奖轨道候选 / Economics track）
> **状态 / Status：** Open — formal statement, NOT proved（开放命题，仅作形式化占位，未完成证明）
> **仓库 / Repo：** `haibo18/doubao-nobel-credit-cycle-kiyotaki-moore-econ-skill`

## 1. 研究背景 / Background

新古典真实商业周期模型通常依赖较大的外生技术冲击来解释总产出波动。1990 年代宏观金融文献提出另一条思路：金融市场不完全（信贷约束、抵押品要求）本身可以把小而暂时的冲击放大为大而持久的周期波动。Nobuhiro Kiyotaki（清滝信宏）与 John Moore 在论文《Credit Cycles》（*Journal of Political Economy* 105(2), 1997, pp. 211–248；此前为 NBER Working Paper 5083, 1995-04）中给出了这一机制最有影响的动态一般均衡表述。

模型设定：贷款人无法强制借款人还款，除非债务有担保（secured）。在此经济中，土地、建筑、机械等**耐用资产具有双重角色**：它们既是生产要素，又是贷款的抵押品。借款人的信贷限额（credit limit）取决于抵押品的未来市场价值，而抵押品价格又取决于信贷规模本身——信贷限额与资产价格之间形成动态反馈。模型中存在两类主体：不耐心、有生产力的借款人（"农民"）与耐心的贷款人（"采集者"），总土地供给固定。

传导链条如下：一个负向、暂时的生产率（或收入分配）冲击使借款人收入下降、现有抵押品贬值；抵押品价值下跌收紧借贷约束，迫使借款人减少支出与投资；支出下降进一步压低资产价格，而更低的抵押品价值又要求更小的借贷，形成多轮反馈（与 Fisher 1933 债务—通缩链条同源）。受冲击的有生产力一方被迫把土地折价卖给低效率的耐心一方（fire sale），资产在部门间重新配置。其结果是：小而暂时的冲击可以产生大而持久的产出与资产价格波动，并把冲击溢出到其他部门。该模型为金融市场不完善如何放大宏观波动、形成深度衰退提供了可解析的组织框架。

**人物与机构：**
- Nobuhiro Kiyotaki（清滝信宏），1955-06-24 生于日本；东京大学经济学学士（1978），哈佛大学经济学博士（1985，导师 Olivier Blanchard，论文《Macroeconomics of Monopolistic Competition》）；先后任 Wisconsin–Madison 助理教授（1985–91）、University of Minnesota 副教授（1991–97，兼 Federal Reserve Bank of Minneapolis 访问）、LSE 教授（1997–2006），2006 年起任普林斯顿大学教授，2012 年起任 Harold H. Helm '20 Professor of Economics and Banking，并任纽约联储学术顾问。荣誉：1997 日本经济学会 Nakahara 奖、1999 Yrjö Jahnsson Award（与 Moore，欧洲经济学会）、2010 Stephen A. Ross 金融经济学奖（与 Moore）、2020 BBVA 知识前沿奖（XIII 届，与 Bernanke、Gertler、Moore）、2014 法兰西银行—图卢兹高等学院货币金融高级奖，英国科学院院士（FBA）、计量经济学会会士。
- John Halstead Hardman Moore，1954-05-07 生，英国公民；剑桥大学数学一等学士（1976），LSE 数学经济学硕士（1980）、经济学博士（1984，导师 Stephen Nickell）；1990 年起任教 LSE，2000 年起任爱丁堡大学教授。荣誉：1999 Yrjö Jahnsson Award（与 Kiyotaki）、2010 Stephen A. Ross 金融经济学奖（与 Kiyotaki）、2020 BBVA 知识前沿奖、2020 法兰西银行—图卢兹高级奖、2017 年 CBE（大英帝国司令勋章），曾任 Royal Economic Society 主席（2015–16）与 Econometric Society 主席（2010），英国科学院院士（1999）。

**理论前置与划界：** 债务合同理论前置为 Oliver Hart 与 John Moore（1994, *QJE* 109: 841–879, "A Theory of Debt Based on the Inalienability of Human Capital"）：人力资本不可剥夺，故债务必须由可被没收的有形资产（土地等）抵押才能强制执行。需与 Bernanke–Gertler（1989, *AER*）的金融加速器（financial accelerator）相区分：后者的摩擦是不对称信息与昂贵状态验证（costly state verification，借款人可隐瞒项目结果、贷款人需付费审计），而 Kiyotaki–Moore（1997）采用的是不完全合同下的抵押约束（collateral constraint），并以两部门、内生资产价格反馈为核心。Ben Bernanke 已于 2022 年获诺贝尔经济学奖（与 Diamond、Dybvig，银行中介与挤兑），Mark Gertler 为其合作者、未获奖，非本课题主体；Diamond–Dybvig 银行挤兑模型属 2022 获奖方向，避让。Kiyotaki–Wright 货币搜寻模型（1989/1993）为另一条独立研究线，不并入本课题。Kiyotaki 与 Moore 方向迄今未获诺贝尔经济学奖。

## 2. 待解命题 / Open Problem

- 在抵押约束与资产价格内生反馈下，信贷限额、土地价格与借款人净值的动态多重均衡与稳定条件如何刻画？小冲击放大为持续周期的阈值与参数条件是什么？
- 两部门 fire-sale 再配置的福利代价、部门间溢出强度，以及与金融加速器（costly state verification）渠道在定量上如何分离？
- 该机制如何映射到现实的信贷周期、杠杆周期与资产负债表衰退：抵押品（房地产、土地）价格、企业杠杆、银行信贷与宏观审慎政策之间的反馈边界？
- 如何把 Kiyotaki–Moore 的抵押约束一般均衡与现代异质性主体宏观（HANK）、金融中介与资产定价文献衔接？

> 说明：本仓库的 `Topic.lean` 仅提供占位 stub（`def candidateStatement : Prop := True`；`theorem candidate : candidateStatement := by sorry`），并未把上述命题完整形式化为可证明定理。

## 3. 预期贡献 / Expected Contribution

- 为宏观金融/信贷周期文献提供可追溯的事实骨架：Kiyotaki–Moore 1997 模型的设定、传导机制、人物履历与所获非诺奖认可（BBVA Frontiers、Ross Prize、Yrjö Jahnsson）。
- 划清本课题与已建仓的开放经济宏观（Dornbusch 超调/Obstfeld–Rogoff Redux）、Rodrik 发展与全球化、Laibson 现期偏好、Kreps 序贯均衡、Camerer 行为博弈、Fehr 社会偏好之间的边界，聚焦"抵押约束—资产价格—信贷反馈"子域。
- 为后续把抵押约束、信贷限额与资产价格反馈形式化为 Lean 4 命题留出占位。

## 4. 局限与风险 / Limitations and Risks

- 「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测**，不代表原创科研成果；Kiyotaki–Moore 方向迄今未获诺贝尔经济学奖。
- 模型为高度 stylized 的解析框架，结论依赖 stark 假设（固定总土地供给、不可投资逆转、两主体类型），定量校准与经验识别存在争议。
- 与 Bernanke–Gertler 金融加速器、Geanakoplos 杠杆周期等相邻渠道在政策含义上交织，易被合并讨论。
- 云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。

## 5. 关键资料 / References

1. Nobuhiro Kiyotaki & John Moore, "Credit Cycles," NBER Working Paper 5083 (1995-04)：https://www.nber.org/papers/w5083
2. Kiyotaki & Moore, "Credit Cycles," *Journal of Political Economy* 105(2), 1997, pp. 211–248（全文 PDF 镜像，PUC-Rio 经济系）：https://www.econ.puc-rio.br/mgarcia/Macro%20II%20-%20Mestrado/KiyotakiMoore1997.pdf
3. BBVA Foundation Frontiers of Knowledge Award（XIII 届）官方 Kiyotaki 页（授奖理由：金融市场不完善放大宏观波动）：https://www.premiosfronterasdelconocimiento.es/galardonados/nobuhiro-kiyotaki/
4. Nobuhiro Kiyotaki 普林斯顿履历（vita, 2024）：https://www.princeton.edu/~kiyotaki/papers/vita9.2024.pdf
5. John Moore 爱丁堡大学履历 CV（2021-09，荣誉与任职）：https://homepages.econ.ed.ac.uk/~jhmoore/papers/John_Moore_CV_Sep_2021.pdf
6. BBVA 官方新闻：Bernanke、Gertler、Kiyotaki、Moore 因金融市场与实体经济相互关系及其危机放大效应获前沿奖（2021-03-05）：https://www.bbva.com/es/premio-fronteras-a-bernanke-gertler-kiyotaki-y-moore-por-establecer-la-interrelacion-entre-los-mercados-financieros-y-su-efecto-amplificador-en-las-crisis/
7. Oliver Hart & John Moore, "A Theory of Debt Based on the Inalienability of Human Capital," *Quarterly Journal of Economics* 109(4), 1994, pp. 841–879（债务合同/抵押强制力理论前置）。

## 6. 仓库结构 / Repository Structure

```
doubao-nobel-credit-cycle-kiyotaki-moore-econ-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md      # 逐条对齐的英文摘要
├── Topic.lean        # Lean 4 开放命题 stub（namespace NobelDaily，sorry 占位）
├── lakefile.toml     # Lake 配置，lean_lib 名 NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 7. 许可 / License

本仓库内容以 **Apache-2.0** 许可发布；仅作选题调研与形式化占位用途，不构成投资、政策或法律建议。

## 8. 诚实边界 / Honesty Disclaimer

「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。本课题为经济学宏观金融/信贷周期方向的公开文献整理，所有事实均可追溯至上方 References。
