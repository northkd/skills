# skills

1、Scientific Agent Skills（科学计算技能包，150 个）
────────────────────────────────────────────────────────────

  1.1  生物信息学与基因组学

      · adaptyv:  蛋白质自动测试与验证平台（云实验室），提交蛋白质序列进行实验表征
      · aeon:  时间序列机器学习，支持分类/回归/聚类/预测/异常检测/分割
      · anndata:  单细胞数据格式（AnnData）操作，.h5ad 文件读写与 scverse 生态集成
      · arboreto:  基因调控网络推断，从转录组数据识别转录因子-靶基因关系
      · bgpt-paper-search:  深度论文搜索，返回 25+ 结构化字段（方法/结果/样本量/质量评分），基于全文而非摘要
      · bids:  脑影像数据结构标准（BIDS），神经科学和生物医学数据集的组织规范
      · biopython:  综合分子生物学工具箱，序列操作/文件解析/NCBI 批量访问/BLAST 自动化
      · bioservices:  统一 Python 接口访问 40+ 生物信息学服务（UniProt/KEGG/ChEMBL/Reactome）
      · bulk-rnaseq:  批量 RNA-seq 全流程：FASTQ → 比对/定量 → 差异表达 → 通路富集
      · cellxgene-census:  查询 CZ CELLxGENE Census，群体规模的单细胞和空间转录组数据
      · gget:  快速查询 20+ 基因组学数据库，基因信息/BLAST/AlphaFold 结构/富集分析
      · gtars:  基因组区间操作，集合代数/重叠/覆盖/共识/tokenization
      · onekgpd:  1000 Genomes 个体级查询，3202 人高覆盖率队列的变异/样本/亲缘关系
      · pathway-enrichment:  通路与基因集富集分析，支持 ORA/GSEA/ssGSEA，覆盖 GO/KEGG/Reactome/WikiPathways
      · phylogenetics:  系统发育分析，MAFFT 多序列比对 + IQ-TREE/FastTree 建树
      · pysam:  基因组文件处理，SAM/BAM/CRAM/VCF/BCF/FASTA 读写与查询
      · scanpy:  单细胞 RNA-seq 标准分析：QC/归一化/降维/聚类/差异表达/可视化
      · scikit-bio:  生物序列与多样性分析，比对/系统发育/αβ多样性/PCoA/PERMANOVA
      · scvelo:  RNA 速度分析，从未剪接/已剪接 mRNA 动态推断细胞状态转换方向
      · scvi-tools:  单细胞深度生成模型，批次校正(scVI)/迁移学习/差异表达/多模态整合
      · tiledbvcf:  基于 TileDB 的高效 VCF 变异数据存储与检索，支持增量样本和并行查询
      · etetoolkit:  系统发育树分析与可视化，Newick/Nexus 读写/拓扑比较/分类学注释
      · deeptools:  NGS 分析工具，BAM→bigWig 转换/QC/热图/谱图，ChIP-seq/RNA-seq/ATAC-seq 可视化
      · pydeseq2:  批量 RNA-seq 差异表达分析，Wald 检验/FDR 校正/LFC 缩减
      · flowio:  流式细胞术 FCS 文件读取，支持 2.0/3.0/3.1 格式
      · genomic-intelligence:  调控序列预测（启动子/剪接/增强子/染色质/表达），云端 transformer DNA 模型

  1.2  化学信息学与药物发现

      · datamol:  RDKit 的 Pythonic 封装，简化分子操作/标准化/描述符/指纹/聚类/3D 构象
      · deepchem:  分子深度学习，ADMET 预测/毒性预测/MoleculeNet 基准，丰富的特征化选项
      · diffdock:  分子对接（蛋白质-小分子），DiffDock 姿态预测/批量对接/虚拟筛选
      · medchem:  药物化学过滤，Lipinski/Veber 规则/PAINS 过滤/结构警示/药物性评估
      · molfeat:  分子特征化（100+ 特征化器），ECFP/MACCs/预训练模型/SMILES→特征向量
      · molecular-dynamics:  分子动力学模拟（OpenMM + MDAnalysis），能量最小化/生产MD/轨迹分析
      · rdkit:  化学信息学核心库，SMILES 解析/描述符/指纹/子结构搜索/2D3D 生成
      · rowan:  云端量子化学平台，pKa 预测/对接/共折叠/构象/渗透性/描述符工作流
      · torchdrug:  深度学习药物发现，分子图/性质预测/自监督预训练/分子生成/逆合成
      · pytdc:  药物发现基准测试，Therapeutics Data Commons 数据集/评估器/分子 oracle

  1.3  蛋白质组学与质谱

      · matchms:  质谱数据处理与比对，MS/MS 文件读写/峰过滤/谱相似性/库匹配
      · pyopenms:  完整质谱分析平台，蛋白质组学/代谢组学/特征检测/肽段鉴定/定量

  1.4  临床研究与循证工作流

      · clinical-decision-support:  临床决策支持研究，准备评估/证据概要/隐私/治理文档（仅研究用途）
      · clinical-reports:  临床报告起草，安全边界的草稿结构与本地确定性检查
      · depmap:  癌症依赖性数据查询，细胞系基因依赖评分(CRISPR)/药物敏感性/基因效应
      · treatment-plans:  治疗方案格式化，由已授权临床医师提供决策后的结构化记录
      · primekg:  精准医学知识图谱查询，基因/药物/疾病/表型的多尺度关系

  1.5  医学影像与数字病理

      · histolab:  全切片影像(WSI)轻量级处理，组织检测/切片提取/染色归一化
      · pacsomatic:  nf-core/pacsomatic 肿瘤体细胞变异 calling 工作流操作工具
      · pathml:  数字病理分析，切片加载/预处理管线/空间图/模型推理规划
      · pydicom:  DICOM 医学影像处理，元数据/传输语法/像素数据/脱敏审查（隐私优先）
      · imaging-data-commons:  NCI 医学影像数据查询与下载，CT/MR/PET 和病理数据集

  1.6  神经科学与电生理

      · neurokit2:  生理信号分析（ECG/EDA/EMG），预处理/事件检测/变异性/复杂度分析
      · neuropixels-analysis:  Neuropixels 胞外记录分析，SpikeInterface 预处理/漂移校正/峰排序
      · pyhealth:  医疗 AI 研究管线，EHR/信号/影像数据集→任务→模型→训练→临床指标

  1.7  机器学习与 AI

      · scikit-learn:  经典机器学习工具箱，分类/回归/聚类/降维/特征选择/交叉验证/管线
      · shap:  模型可解释性（SHAP 值），特征归因/解释器选择/局部全局可视化
      · pytorch-lightning:  深度学习训练框架，LightningModule/Trainer/多GPU/分布式训练/DDP/FSDP
      · transformers:  Hugging Face Transformers，模型加载/推理/微调/分词器/训练参数
      · stable-baselines3:  强化学习算法（PPO/SAC/DQN/TD3/DDPG/A2C），scikit-learn 风格 API
      · pufferlib:  强化学习环境向量化与训练，支持 PufferLib 3.0/4.0
      · aeon:  时间序列机器学习（同 1.1），分类/回归/聚类/预测/异常检测
      · pymc:  贝叶斯统计建模，层次模型/MCMC(NUTS)/变分推断/模型比较
      · pymoo:  多目标优化框架，NSGA-II/NSGA-III/MOEA/D/Pareto 前沿/约束处理
      · torch-geometric:  图神经网络（PyG），节点/边/图分类/GCN/GAT/GraphSAGE/异构图
      · umap-learn:  非线性降维（UMAP），2D/3D 嵌入/聚类预处理/监督半监督/DensMAP
      · statsmodels:  专业统计建模，OLS/GLM/混合模型/ARIMA/诊断/推断/系数表
      · scikit-survival:  生存分析，右删失/竞争风险/模型选择/概率预测/删失感知指标
      · cirq:  Google 量子计算框架，噪声感知电路设计/量子表征实验
      · pennylane:  量子机器学习框架，自动微分/混合量子经典模型/设备可移植
      · qiskit:  IBM 量子计算，电路构建/模拟/转译/QPU 执行/错误缓解
      · qutip:  量子系统模拟（QuTiP 5），确定/轨迹/稳态/谱/相空间工作流

  1.8  材料科学与物理

      · pymatgen:  ⭐ 晶体结构分析核心库，CIF 读写/配位环境/相图/对称性/Materials Project 查询
      · cobrapy:  约束基代谢建模（COBRA），FBA/FVA/基因敲除/通量采样/SBML 模型
      · astropy:  天文/天体物理计算，单位/坐标/FITS 读写/表/时间系统/宇宙学
      · networkx:  复杂网络分析，图算法/最短路径/中心性/社区检测/网络可视化

  1.9  工程与仿真

      · fluidsim:  计算流体力学模拟（FluidSim），求解器选择/参数审查/FFT/MPI/输出诊断
      · matlab:  MATLAB/GNU Octave 数值计算，数组/表格/图形/MAT 文件/Python 互操作
      · simpy:  离散事件仿真（SimPy 4.1），事件/资源/中断/监控/复制/预热/输出分析
      · sympy:  符号数学计算，代数/微积分/方程求解/符号线性代数/LaTeX 代码生成

  1.10  数据分析与可视化

      · matplotlib:  底层绑图库，完全自定义控制，导出 PNG/PDF/SVG 用于出版
      · seaborn:  统计可视化，箱线图/小提琴图/配对图/热力图，pandas 集成
      · scientific-visualization:  科学可视化综合，出版级多面板图/不确定性/色盲审查/期刊导出
      · dask:  大规模并行数据处理，超越内存的 pandas/NumPy 工作流/分布式ML
      · polars:  高性能 DataFrame 库，惰性查询优化/并行执行/流式超核/Arrow 互操作
      · polars-bio:  基因组区间高性能操作（Polars），BED/VCF/BAM/GFF 重叠/合并/覆盖
      · vaex:  十亿行级数据分析，零拷贝/惰性求值/快速聚合/内存外 ML
      · zarr-python:  分块 N 维数组存储（Zarr 3），压缩/并行IO/S3/NumPy/Dask 兼容
      · database-lookup:  统一查询 78 个公共科学数据库，确定性 REST API/分页/来源追踪
      · exploratory-data-analysis:  探索性数据分析，CSV/TSV/JSON/缺失值/异常值/泄露审计/EDA 报告
      · experimental-design:  实验设计，随机化/区组/因子/分数因子/交叉/聚类/序贯设计
      · statistical-analysis:  统计引导分析，检验选择/假设检查/效应量/贝叶斯替代/APA 报告
      · statistical-power:  统计功效与样本量计算，t 检验/ANOVA/比例/相关/回归/混合模型/聚类设计
      · infographics:  AI 信息图制作，10 种类型/8 种行业风格/色盲安全调色板
      · markdown-mermaid-writing:  Markdown 与 Mermaid 图表写作，24 种图表类型/9 种文档模板
      · get-available-resources:  检测主机资源（CPU/内存/磁盘/加速器），用于资源感知规划

  1.11  实验室自动化

      · benchling-integration:  Benchling SDK/REST API 集成，注册实体/库存/ELN/工作流/数据仓库
      · ginkgo-cloud-lab:  Ginkgo 云实验室，蛋白表达纯化/IVT RNA/热位移/Echo-MS/SPR
      · labarchive-integration:  LabArchives ELN/Inventory API 集成，签名请求/用户授权/容器验证
      · lamindb:  LaminDB 生物数据管理，制品注册/查询/血统追踪/验证/工作流集成
      · opentrons-integration:  Opentrons 液体处理机器人协议编写/审查/模拟（Flex/OT-2）
      · protocolsio-integration:  protocols.io 数据读取/验证/导出，REST/MCP 合约
      · pylabrobot:  PyLabRobot 实验室自动化，液体处理规划/模拟/多供应商设备集成
      · dnanexus-integration:  DNAnexus 基因组平台，dx CLI/dxpy/应用/工作流/项目自动化
      · latchbio-integration:  LatchBio 生物信息工作流平台，Python SDK/Nextflow/Snakemake
      · nextflow:  Nextflow 数据管线引擎，DSL2/nf-core/执行器/容器/HPC/云扩展
      · omero-integration:  OMERO 显微镜数据管理，图像/注释/ROI/渲染/导入导出

  1.12  多组学与系统生物学

      · geniml:  基因组区间机器学习，BED 验证/Region2Vec/scEmbed/共识宇宙
      · primekg:  精准医学知识图谱（同 1.4）

  1.13  蛋白质工程与设计

      · esm:  蛋白质语言模型（Meta ESM），ESM3/ESMC/ESMFold2 折叠工作流
      · glycoengineering:  糖基化工程，N/O 糖基化预测/治疗性抗体优化/疫苗设计
      · tamarind:  云端蛋白结构预测与设计，AlphaFold/Boltz/RFdiffusion/ProteinMPNN/DiffDock
      · diffdock:  分子对接（同 1.2）

  1.14  科学交流与文档

      · sci-docx:  Word 文档处理（.docx），创建/读取/编辑/格式化/目录/页眉页脚（sci版，侧重科学计算场景）
      · sci-pdf:  PDF 处理，读取/提取/合并/拆分/水印/OCR/加密解密（sci版）
      · sci-pptx:  PPT 演示文稿处理，创建/读取/编辑/模板/演讲备注（sci版）
      · sci-xlsx:  Excel 表格处理，创建/编辑/分析/公式/格式化/多工作表（sci版，侧重科学计算）
      · sci-exa-search:  Exa AI 搜索（科学版），语义搜索/学术论文过滤/URL 批量提取
      · citation-management:  引用管理，Google Scholar/PubMed 搜索/元数据提取/BibTeX 生成/验证
      · generate-image:  AI 图片生成（FLUX.2 Pro/Nano Banana 2），通用图片/插画/概念图
      · hypothesis-generation:  科学假说生成，证据约束的候选假说/对立解释/可检验预测/预注册
      · latex-posters:  LaTeX 海报制作（beamerposter/tikzposter/baposter），会议海报/学术交流
      · literature-review:  系统性文献综述，多数据库检索/元分析/引用验证/多引用格式
      · paper-lookup:  10 个学术数据库论文检索（PubMed/arXiv/Semantic Scholar 等），可复现来源追踪
      · paperzilla:  Paperzilla 论文推荐与讨论，项目推荐/经典论文/Markdown 摘要/Atom feed
      · parallel-web:  Parallel CLI 网络搜索，URL 提取/深度研究/结构化数据/实体发现/持续监控
      · peer-review:  同行评审起草，证据约束/建设性评审/报告指南/声明-证据检查
      · pptx-posters:  宏免费 PPTX 海报制作，作者审核内容/物理尺寸/打印检查
      · research-grants:  基金申请撰写（NSF/NIH/DOE/DARPA），机构特定格式/预算/影响陈述
      · research-lookup:  学术证据汇编，Parallel Search/Extract/Research 多层文献检索
      · scientific-brainstorming:  科学头脑风暴，独立生成/结构化讨论/显式假设/对抗审查/决策日志
      · scientific-critical-thinking:  科学批判性思维，实验设计评估/偏倚识别/证据分级(GRADE/Cochrane)
      · scientific-schematics:  科学示意图生成（Nano Banana 2 AI），神经网络/系统图/流程图/生物通路
      · scientific-slides:  科学幻灯片制作，PowerPoint/LaTeX Beamer，结构/模板/时间指导
      · scientific-writing:  科学写作（循证追踪），草稿/修订/审计，证据来源/报告指南/一致性检查
      · scholar-evaluation:  学术评价（低风险定性），发展性评审/质量审计，不用于排名或重大决策
      · venue-templates:  投稿模板，期刊/会议/海报/基金的 LaTeX 脚手架与格式指导
      · what-if-oracle:  情景分析（4-6 分支），最佳/可能/最差/ wildcard/反向/二阶效应探索
      · liteparse:  本地文档/PDF 解析，空间文本/边界框/OCR/批量摄入/页面截图
      · markitdown:  文档转 Markdown（Microsoft MarkItDown），Office/PDF/数据格式/批量/视觉OCR
      · market-research-reports:  市场研究报告，证据追踪/假设驱动规模估算/预测敏感性/TAM/SAM/SOM
      · pyzotero:  Zotero 参考文献管理，Python 客户端/条目操作/集合/标签/附件/PDF 上传

  1.15  基础设施与平台

      · modal:  Modal 无服务器云平台，GPU 按需/模型部署/批处理/Web 端点/自动缩容
      · optimize-for-gpu:  GPU 加速，CuPy/Numba CUDA/Warp/cuDF/cuML/cuGraph，加速 NumPy/pandas/sklearn
      · pi-agent:  Pi 终端编程框架，SDK/RPC/扩展/自定义 provider/TUI 组件/会话工具
      · hugging-science:  Hugging Face 科学资源目录，17 个科学领域的数据集/模型/Spaces
      · usfiscaldata:  美国财政数据 REST API，国债/财政报表/拍卖/利率/汇率/储蓄债券
      · iso-13485-certification:  ISO 13485 医疗器械质量体系，QMS 范围/受控文档/证据清单准备
      · autoskill:  自动检测重复工作流并生成 skill（需 screenpipe 守护进程）
      · arbor:  假设树精炼（HTR），迭代优化代码/模型/数据，防止过拟合开发集
      · hypogenic:  HypoGeniC/HypoRefine 文本数据集假说生成，候选模式与任务预测统计
      · consciousness-council:  多视角专家讨论，不同角度/魔鬼代言人/复杂决策/权衡分析
      · dhdna-profiler:  认知签名分析，从文本提取思维模式/推理风格/决策特征
      · pacsomatic:  nf-core/pacsomatic 肿瘤体细胞变异工作流操作（同 1.5）
      · timesfm-forecasting:  Google TimesFM 零样本时序预测，无需训练即可预测单变量时间序列
      · vast-gpu:  vast.ai 租用 GPU 实例，按需/创建/管理/销毁

2、ARIS 研究流程 Skills（学术研究自动化框架，89 个）
────────────────────────────────────────────────────────────

  2.1  工作流管线（Workflow 1-6）

      · idea-discovery:  工作流1：找 idea 全流程，从方向到文献到 idea 到验证
      · idea-discovery-robot:  工作流1（机器人版）：机器人/具身 AI 方向的 idea 发现
      · experiment-bridge:  工作流1.5：从计划到实验的桥接，读 EXPERIMENT_PLAN.md 并实现
      · research-pipeline:  全流程一键启动：找 idea → 实验 → 审稿 → 投稿 → PDF
      · research-refine-pipeline:  方案细化 + 实验计划一步到位，串联 research-refine 和 experiment-plan
      · paper-writing:  工作流3：写论文全流程，从叙述报告到投稿级 PDF
      · rebuttal:  工作流4：回复审稿人，解析审稿意见/强制覆盖/安全文本回复
      · resubmit-pipeline:  工作流5：被拒后改投其他会议，不新增实验/不改 bib/不改框架

  2.2  Idea 与方案

      · idea-creator:  头脑风暴，生成和排序研究 idea
      · novelty-check:  查新：验证研究 idea 是否已被做过
      · research-refine:  方案细化：把模糊方向变成具体可执行的方法方案
      · experiment-plan:  制定详细实验计划：消融矩阵/评估协议/运行顺序/计算预算

  2.3  文献搜索

      · arxiv:  搜索/下载 arXiv 论文，保存到本地论文库
      · semantic-scholar:  搜索正式发表论文（IEEE/ACM/Springer），含引用数/会议/TLDR
      · openalex:  OpenAlex API 搜索，开放引用数据/机构信息/资助信息
      · deepxiv:  分层论文访问，趋势/章节级阅读/递进式全文
      · alphaxiv:  单篇论文快速摘要，AlphaXiv LLM 优化摘要，分层源回退
      · gemini-search:  Gemini AI 搜索论文，广泛文献发现（⚠️ 需 API key）
      · exa-search:  Exa AI 搜索，语义搜索/内容提取（⚠️ 需 API key）
      · research-lit:  通用文献搜索与分析，找论文/相关工作/摘要
      · comm-lit-review:  通信领域文献综述，无线/网络/卫星/5G/协议/调度

  2.4  实验与计算

      · run-experiment:  部署和运行 ML 实验（⚠️ 需 GPU 服务器）
      · experiment-queue:  SSH 批量实验队列，多种子/多配置/OOM 重试（⚠️ 需 GPU）
      · monitor-experiment:  监控实验进度，检查结果/收集输出
      · training-check:  交互式训练监控，NaN/发散/停滞检测
      · system-profile:  性能分析：脚本/进程/GPU/内存/互联瓶颈
      · experiment-audit:  实验完整性审计，防止虚假结果/分数归一化欺诈/幽灵结果
      · dse-loop:  设计空间探索循环，运行/分析/调参/迭代直到目标达成
      · serverless-modal:  Modal 无服务器 GPU（❌ 需账号）
      · vast-gpu:  vast.ai 租 GPU（❌ 需账号）
      · qzcli:  启智平台 GPU 作业管理（❌ 需账号）

  2.5  结果分析与验证

      · analyze-results:  分析实验结果，计算统计量/生成对比表/提取洞察
      · result-to-claim:  判断结果支持哪些 claims，哪些不支持，还缺什么证据
      · ablation-planner:  设计消融实验（论文投稿前必需），从审稿人视角设计
      · paper-claim-audit:  审查论文数据，零上下文验证每个数字与原始结果对应
      · citation-audit:  审查引用，验证每条参考文献的真实性/归属/语境

  2.6  论文写作

      · paper-plan:  写大纲：从审稿结论和实验结果到论文结构
      · paper-write:  逐节写 LaTeX 论文，从大纲生成各节内容
      · paper-compile:  编译 LaTeX → PDF，修复错误/验证输出（❌ 需安装 LaTeX）
      · paper-figure:  从实验结果生成出版级图表
      · paper-illustration:  AI 生成论文插图（⚠️ 需 Gemini API）
      · paper-illustration-image2:  AI 生成插图（❌ 需 Codex 图片生成）
      · formula-derivation:  公式推导，组织假设/散乱方程→连贯推导链/论文级文档
      · proof-writer:  数学证明撰写，定理/引理/推论的严谨证明
      · proof-checker:  数学证明验证，跨模型审查识别证明缺口并修补
      · kill-argument:  对抗性审查，构造最强拒稿理由→辩护→暴露仍未解决的关键问题
      · writing-systems-papers:  系统论文结构蓝图（OSDI/SOSP/ASPLOS/NSDI/EuroSys），段落级模板

  2.7  报告与展示

      · paper-slides:  生成 Beamer + PPTX 幻灯片，含演讲备注和讲稿
      · paper-talk:  会议 talk 全流程：论文→幻灯片→逐页打磨→保障检查→导出
      · slides-polish:  幻灯片逐页打磨，字体/视觉权重/溢出/斜体泄漏修复
      · paper-poster-html:  生成 HTML/CSS 学术海报，测量驱动/双色设计/打印级 PDF
      · paper-poster:  已废弃，重定向到 paper-poster-html
      · render-html:  将 ARIS 产物（IDEA_REPORT/AUTO_REVIEW 等）渲染为单文件 HTML
      · mermaid-diagram:  Mermaid 图表生成，流程图/时序图/类图/ER 图/甘特图等
      · figure-spec:  确定性矢量架构图（SVG），从 JSON FigureSpec 生成出版级图
      · pixel-art:  像素艺术 SVG 插图，README/文档/幻灯片装饰

  2.8  审稿与投稿

      · research-review:  外部深度审稿，用不同模型交叉审（Kimi-K2.6 审 DeepSeek）
      · auto-review-loop:  自主多轮审稿循环，审→修→再审直到通过
      · auto-review-loop-llm:  用 OpenAI 兼容 API 的审稿循环（可配 llm-chat MCP）
      · auto-review-loop-minimax:  用 MiniMax API 的审稿循环
      · auto-paper-improvement-loop:  论文自主润色循环，GPT-5.5 审→修→再编，2 轮
      · overleaf-sync:  Overleaf 双向同步，本地编辑+协作者在线编辑

  2.9  知识管理

      · research-wiki:  研究知识库，持久积累论文/idea/实验/claim 及其关系
      · wiki-enrich:  填充知识库中论文的详细内容（自动补完 TODO 段落）

  2.10  专利管线

      · patent-pipeline:  专利撰写全流程（CN/US/EP），发明→权利要求→说明书→格式
      · invention-structuring:  构建发明披露，把粗糙想法结构化为专利就绪格式
      · claims-drafting:  撰写权利要求书，专利管线的核心技能
      · specification-writing:  撰写专利说明书，从权利要求和发明披露生成完整说明书
      · figure-description:  专利附图说明，处理附图并生成正式图示描述
      · embodiment-description:  撰写实施例，详细描述如何实施发明
      · patent-novelty-check:  专利查新，评估新颖性和非显而易见性
      · patent-review:  专利审查意见模拟，获取外部审查员审稿
      · prior-art-search:  现有技术检索，搜索专利库和学术文献中的相关先有技术
      · jurisdiction-format:  专利格式转换，CN/US/EP 三地格式编译

  2.11  基金申请

      · grant-proposal:  基金申请撰写，支持 NSFC/NSF/ERC/DFG/KAKENHI 等

  2.12  ARIS 共享规则（aris-shared-references）

      · aris-shared-references:  容器目录，包含 19 个共享规则子目录：
      assurance-contract:  保障契约：确保输出满足最低质量标准
      citation-discipline:  引用纪律：引用规范与来源追踪
      effort-contract:  工作量契约：明确每步工作量预期
      experiment-integrity:  实验完整性：防止数据造假和结果操纵
      integration-contract:  集成契约：技能间接口与数据流规范
      output-language:  输出语言规范：控制输出语言和术语
      output-manifest:  输出清单：每次运行产出的文件清单
      output-versioning:  输出版本管理：追踪每次输出的版本
      patent-format-cn:  中国专利格式规范
      patent-format-ep:  欧洲专利格式规范
      patent-format-us:  美国专利格式规范
      patent-writing-principles:  专利撰写原则：通用写作准则
      prior-art-databases:  现有技术数据库：先有技术检索源列表
      review-tracing:  审查追踪：记录审稿意见和修改历史
      reviewer-independence:  审稿人独立性：确保审稿人之间无信息泄露
      reviewer-routing:  审稿人路由：根据内容选择合适审稿人
      venue-checklists:  会议检查清单：各会议投稿要求清单
      wiki-helper-resolution:  Wiki 辅助解析：知识库辅助工具
      writing-principles:  写作原则：学术写作通用准则

  2.13  ARIS 扩展（aris-extensions）

      · aris-extensions:  容器目录，包含材料研究管线扩展：
      material-research-pipeline:  材料研究管线：文献索引→干运行计算规划→claim 审计→报告

3、其他独立 Skills（4 个）
────────────────────────────────────────────────────────────

  3.1  独立安装的研究工具

      · ml-predictor:  本地 CPU 机器学习预测技能，多种算法自动对比，生成可视化图表和 HTML 报告，适合 107 样本小数据集
      · planning-with-files:  文件式任务规划，创建 task_plan.md/findings.md/progress.md，支持会话恢复，适合 5 步以上复杂研究任务
      · ai-battery-deepread:  AI 电池论文精读，技术路线拆解/可行性评估/落地行动清单，完全基于用户提供的原文

  3.2  视频制作

      · remotion-best-practices:  Remotion 视频制作最佳实践，React 视频创建框架，字幕/音频可视化/3D/动画/转场

4、文档格式 Skills（ARIS 版，与 sci- 版对照）
────────────────────────────────────────────────────────────

  4.1  文件格式处理

      · docx:  Word 文档处理（ARIS 版），侧重学术研究工作流，与 ARIS 管线深度集成。同名 sci-docx 侧重科学计算场景
      · pdf:  PDF 处理（ARIS 版），侧重学术研究场景。同名 sci-pdf 侧重科学计算场景
      · pptx:  PPT 演示文稿处理（ARIS 版），侧重学术研究场景。同名 sci-pptx 侧重科学计算场景
      · xlsx:  Excel 表格处理（ARIS 版），侧重学术研究场景。同名 sci-xlsx 侧重科学计算场景


5、按研究阶段速查表

你的研究：Na 离子固态电解质结构描述符与电导率关系（107 样本，CPU 环境）

┌──────────────────────────────────────────────────────────────────────────┐
│ 阶段 1：文献收集                                                         │
├──────────────────────────────────────────────────────────────────────────┤
│ arxiv, semantic-scholar, openalex, deepxiv, research-lit                │
│ novelty-check, literature-review(sci), paper-lookup                     │
│ bgpt-paper-search, ai-battery-deepread                                  │
└──────────────────────────────────────────────────────────────────────────┘
          ↓
┌──────────────────────────────────────────────────────────────────────────┐
│ 阶段 2：结构分析（CIF → 描述符）                                         │
├──────────────────────────────────────────────────────────────────────────┤
│ pymatgen(sci) ← 核心！CIF读写、配位环境、通道分析                        │
│ database-lookup(sci) ← 查 Materials Project 等                          │
│ matplotlib(sci), seaborn(sci) ← 描述符分布可视化                         │
└──────────────────────────────────────────────────────────────────────────┘
          ↓
┌──────────────────────────────────────────────────────────────────────────┐
│ 阶段 3：ML 相关性分析                                                    │
├──────────────────────────────────────────────────────────────────────────┤
│ scikit-learn(sci) ← 随机森林/LASSO/交叉验证                             │
│ shap(sci) ← SHAP 特征重要性                                             │
│ ml-predictor ← CPU 友好，多算法自动对比                                   │
│ statistical-analysis(sci), statsmodels(sci) ← 统计检验                   │
│ exploratory-data-analysis(sci) ← EDA                                     │
└──────────────────────────────────────────────────────────────────────────┘
          ↓
┌──────────────────────────────────────────────────────────────────────────┐
│ 阶段 4：数据库筛选                                                       │
├──────────────────────────────────────────────────────────────────────────┤
│ database-lookup(sci) ← Materials Project 高通量查询                      │
│ pymatgen(sci) ← 批量结构分析                                             │
│ polars(sci) ← 筛选结果后处理                                             │
└──────────────────────────────────────────────────────────────────────────┘
          ↓
┌──────────────────────────────────────────────────────────────────────────┐
│ 阶段 5：DFT 验证与论文写作                                               │
├──────────────────────────────────────────────────────────────────────────┤
│ paper-plan → paper-write → paper-writing                                 │
│ paper-figure, matplotlib(sci), scientific-visualization(sci)             │
│ formula-derivation, figure-spec, mermaid-diagram                         │
│ research-review, auto-review-loop                                        │
│ paper-compile（需安装 LaTeX）                                             │
└──────────────────────────────────────────────────────────────────────────┘

================================================================================

# 本机 Skills 说明（待并入 northkd/skills README）

> 本文档整理本机（`~/.claude/skills/` + `~/.skillshub/` + 插件市场）已安装、但**尚未被现有 README 第 1-5 章覆盖**的 skill，作为可追加到 README 的新章节（从第 6 章起）。
>
> 已在现有 README 中记录、此处不重复的内容：
> - 第 2 章 ARIS 研究流程 Skills（89 个，本机 `~/.claude/skills/` 下的 67 个主线 skill + `skills-codex/` 68 个 Codex 镜像 + `skills-codex-claude-review/`(8) / `skills-codex-gemini-review/`(15) 两个审稿覆盖层）
>   - 来源：https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep （用户 fork：https://github.com/northkd/aris-codex-skills ）
> - 第 4 章 文档格式 Skills（docx / pdf / pptx / xlsx，ARIS 版）
>
> 体例沿用现有 README：大合集按项目计并给出分组，独立 skill 逐条给出一句话描述；每章首行 `来源：` 给出 GitHub 地址（同一来源只写一个）。
>
> 注：oh-my-codex（Yeachan-Heo/oh-my-codex）相关的 16 个 skill 已从本机移除，本文档不再收录。

---

6、MatClaw 材料计算技能库（新增，241 个：1 入口 + 240 workflow，44 分组）
────────────────────────────────────────────────────────────
  来源：https://github.com/DingyangLyu/MatClaw

  · matclaw-materials:  材料科学计算技能库入口，240 个自包含 workflow（提取自 MatClaw agent 容器），覆盖 DFT/QE、MD/LAMMPS、吸附/RASPA3、MLIP/MACE、声子、缺陷、表面、催化、电池、光谱、相图等；运行时按需检查主机环境（QE 7.5/LAMMPS/RASPA3/MACE/CHGNet/SevenNet/MatGL/pymatgen/ASE/phonopy 等）

  6.1  分组一览（44 个分组及若干独立工具，按主题排列）

      · 2d-materials:  二维材料（带边/层操作/堆叠能/真空层调整）
      · advanced-electronic:  高级电子结构方法（GW/Hubbard-U/SOC/拓扑不变量/vdW）
      · alloy-disorder:  合金无序建模（cluster-expansion/SQS 生成）
      · band-advanced:  高级能带（3D 能带/能带反折叠/杂化 DFT 能带）
      · battery-electrode:  电池电极分析（嵌入电压/离子扩散）
      · biomolecular-md:  生物分子动力学（OpenMM 模拟）
      · bonding-analysis:  成键分析（Bader/电荷密度/ELF/COHP 等 10 项)
      · catalysis-electrochem:  催化与电化学（带中心/NEB/隐式溶剂/反应动力学等 6 项）
      · catalyst-screening:  催化剂筛选（d 带中心/过电位/标度关系）
      · code-interfaces:  代码接口与转换（BoltzTraP/IFC/phonopy/QE 转换/Wannier90）
      · deepchem:  分子深度学习（ADMET/毒性预测/MoleculeNet 基准）
      · defects-reactions:  缺陷与反应（13 项：ART/吸附/构型坐标/缺陷热力学/迁移势垒等）
      · dft-corrections:  DFT 修正（Hubbard-U/SOC/vdW 校正）
      · electron-phonon:  电声耦合性质（形变势/电子输运/电声耦合/超导）
      · electronic-structure:  电子结构计算（8 项：能带/收敛测试/DOS/IPR/投影等）
      · fermi-surface:  费米面计算（2D/3D/投影费米面）
      · ferroelectric:  铁电性质（Born 有效电荷/介电张量/翻转/压电/极化）
      · general-tools:  通用研究工具索引（文献检索/绘图/文档/数据分析/符号数学）
      · high-throughput:  高通量计算工作流（8 项：批量计算/筛选/收敛自动化等）
      · interface:  界面与缺陷结构（晶界/异质结）
      · kpath-utilities:  K 路径工具（1D/2D/体相/CP2K/phonopy）
      · magnetic-properties:  磁性质（磁各向异性/磁有序/自旋极化）
      · materials-compute:  材料计算环境参考与索引（运行任何材料计算前先读）
      · materials-databases:  材料数据库（2D 半导体/Materials Project 查询）
      · mechanical-properties:  力学性质（弹性常数/能量应变/状态方程/应力应变）
      · mlip-guide:  机器学习原子间势（MACE/验证/torchsim/通用 MLIP）
      · molecular-qchem:  分子量子化学（Gaussian 工作流）
      · monte-carlo:  蒙特卡洛模拟（吸附等温线/气体吸附分离/GCMC/孔分析）
      · optical-properties:  光学性质（吸收谱/介电函数/联合 DOS/光导/SLME/跃迁偶极）
      · phase-diagram:  相图（凸包/Pourbaix 图）
      · phase-transition:  相变（非晶/熔点共存/metadynamics/有序参数/相图）
      · piezoelectric:  压电性质（压电张量）
      · potential-analysis:  势分析（宏观平均/平面平均/功函数）
      · rdkit:  化学信息学（SMILES/描述符/指纹/子结构搜索）
      · semiconductor-kit:  半导体工具包（有效质量/带隙/费米速度）
      · spectroscopy:  光谱模拟（Raman-IR/XAS-XANES）
      · spin-texture:  自旋结构（2D/3D 自旋结构）
      · structure-models:  高级结构模型（8 项：合金/缺陷/异质结/摩尔/纳米线/量子点等）
      · structure-tools:  结构工具（8 项：高级优化/格式转换/输入生成/结构编辑/匹配等）
      · surface-energy:  表面能计算（表面能/Wulff 构造）
      · thermal-properties:  热性质（13 项：非谐/键分布/自由能/Gruneisen/MD 轨迹等）
      · thermoconductivity:  热导率（晶格热导）
      · topological:  拓扑性质（Berry 曲率/Z2 不变量）
      · transport-properties:  输运性质（Boltzmann 输运/k 点输运）
      · wannier-functions:  Wannier 函数（Wannier90 工作流）
      · wavefunction-analysis:  波函数分析（实空间波函数/宇称）

  6.2  MatClaw 内附通用科学工具（位于 library/general-tools 等，非材料专用）

      · matplotlib:  底层绑图库，完全自定义控制，导出 PNG/PDF/SVG
      · seaborn:  统计可视化，箱线/小提琴/配对/热力图，pandas 集成
      · plotly:  交互式可视化，悬停/缩放/web 嵌入图表
      · sympy:  符号数学，代数/微积分/方程求解/LaTeX 生成
      · scientific-visualization:  出版级多面板图/不确定性/色盲审查/期刊导出
      · scientific-writing:  科学写作，整段成文（非要点），两阶段流程
      · exploratory-data-analysis:  200+ 格式科学数据 EDA，缺失值/异常值/泄露审计
      · statistical-analysis:  引导式统计分析，检验选择/假设检查/效应量/APA 报告
      · citation-management:  引用管理，Scholar/PubMed 检索/元数据/BibTeX
      · latex-posters:  LaTeX 海报（beamerposter/tikzposter/baposter）
      · arxiv-database:  arXiv Atom API 预印本检索
      · openalex-database:  OpenAlex 学术文献查询与分析
      · paper-fetcher:  按 DOI 从 Sci-Hub 抓取论文 PDF
      · scihub-paper-downloader:  按 DOI 获取 Sci-Hub PDF 链接
      · agent-browser:  通用网页浏览（研究/阅读/填表/截图/数据提取/测试）
      · firecrawl-web:  网页抓取/截图/结构化数据/搜索/文档爬取
      · molecular-dynamics:  分子动力学模拟（OpenMM + MDAnalysis）

7、通用软件开发与工程技能（15 个）
────────────────────────────────────────────────────────────
  来源：https://github.com/obra/superpowers （14 个 superpowers skill）
        https://github.com/openai/codex-plugin-cc （gpt-5-4-prompting）

  · brainstorming:  创意工作前的强制探索技能，理清需求与方案后再动手
  · writing-plans:  多步任务动代码前，把规格/需求写成实现计划
  · executing-plans:  在独立会话中执行已写好的实现计划，带审查检查点
  · subagent-driven-development:  当前会话内用子 agent 执行含独立任务的实现计划
  · dispatching-parallel-agents:  2+ 个无依赖独立任务时并行派发子 agent
  · test-driven-development:  实现任何功能/修 bug 前，先写测试
  · systematic-debugging:  遇到 bug/测试失败/异常行为，在提方案前先系统排查
  · requesting-code-review:  完成任务/重大功能/合并前，主动请求审查
  · receiving-code-review:  收到审查反馈后、动手改之前先评估反馈合理性
  · finishing-a-development-branch:  实现完成且测试通过后，决定如何收尾合并
  · using-git-worktrees:  开需隔离的特性工作或执行计划前，先建 git worktree
  · verification-before-completion:  声明"完成/修好/通过"前，强制跑验证命令
  · writing-skills:  创建/编辑/校验 skill
  · using-superpowers:  会话起始技能，建立 skill 发现与调用规范
  · gpt-5-4-prompting:  Codex/GPT-5.4 提示词编写内部指南（编码/审查/诊断/研究）（codex 插件）

8、多 Agent 与 Codex 协作（3 个）
────────────────────────────────────────────────────────────
  来源：https://github.com/openai/codex-plugin-cc （codex-cli-runtime/codex-result-handling）
        https://github.com/harrymunro/nelson （nelson）

  · codex-cli-runtime:  从 Claude Code 调用 codex-companion 运行时的内部契约（codex 插件）
  · codex-result-handling:  把 Codex 辅助输出呈现给用户的内部规范（codex 插件）
  · nelson:  多 agent 任务编排，皇家海军中队隐喻（任务规划->并行->收尾）（nelson）

9、CatGo 计算材料高通量 campaign（4 个）
────────────────────────────────────────────────────────────
  来源：https://github.com/Hello-QM/catgo-LRG

  · catgo-campaign:  CatGo 文件优先 md 编排"campaign"，多步/高通量计算材料研究（如 SAA HER 筛选）
  · catgo-campaign-conventions:  CatGo md 编排 campaign 的编写规范（渐进式 markdown、README+INDEX、日志）
  · catgo-campaign-loop:  运行与恢复 CatGo md 编排轮询循环，每轮委派子 agent、强制收敛验证
  · catgo-gibbs-pipeline:  用 VASP 计算吸附/反应 Gibbs 自由能、自由能图、电化学过电位（HER/ORR/OER/CO2RR/NRR）

10、Na 离子电池文献与数据管线（4 个）
────────────────────────────────────────────────────────────
  来源：自建（northkd；na-ion-browser-cif 软链自 ~/.skillshub/）

  · na-ion-select:  批量 Na 离子文献筛选，一个主 agent + 窄域语义 worker，字段只问一次
  · na-ion-select-ulw:  同上，每篇额外强制 ulw-loop 首遍处理
  · na-ion-miner:  从 PDF 转换的本地 markdown/json 提取、校验、发布 Na 快离子导体论文数据
  · na-ion-browser-cif:  浏览/查询 Na 离子导体 CIF 结构（软链至 ~/.skillshub/）

11、论文获取与下载（6 个）
────────────────────────────────────────────────────────────
  来源：https://github.com/VoltAgent/awesome-openclaw-skills （openclaw 两项）
        https://github.com/leodongdong/ref-downloader-skill （ref-downloader）
        https://github.com/northkd/spis-downloader-skill （spis-downloader）
        sciencedirect-si、weidu-scholar-paper-download 自建（northkd）

  · openclaw-skills-paper-fetcher (paper-fetcher):  按 DOI 从 Sci-Hub 下载论文 PDF，命名存入 research/papers/
  · openclaw-skills-scihub-paper-downloader (scihub-paper-downloader):  按 DOI 获取 Sci-Hub PDF 链接
  · ref-downloader:  批量下载一篇论文的全部参考文献
  · spis-downloader:  经 SPIS 搜索/请求/下载论文
  · weidu-scholar-paper-download:  经纬度学术资源在线 / Weidu Scholar / HNLAT SPIS 查找、下载或请求论文（自建 northkd）
  · sciencedirect-si:  无需全文权限，下载 ScienceDirect 文章的补充材料（SI/支持材料）（自建 northkd）

12、浏览器与网页自动化（3 个）
────────────────────────────────────────────────────────────
  来源：https://github.com/lackeyjb/playwright-skill （playwright/playwright-cli）
        https://github.com/bexgboost/firecrawl-claude-code-skill （firecrawl）

  · playwright:  从终端自动化真实浏览器（导航/填表/快照/截图/数据提取/UI 测试）
  · playwright-cli:  浏览器交互自动化、网页测试与 Playwright 测试用例
  · firecrawl (firecrawl-web):  网页内容抓取/截图/结构化数据/搜索/文档站点爬取

13、文档处理与可视化（补充第 4 章之外，4 项）
────────────────────────────────────────────────────────────
  来源：https://github.com/appautomaton/document-SKILLs （document-SKILLs）
        https://github.com/Nebutra/MinerU-Skill （mineru；上游 https://github.com/opendatalab/MinerU ；fork https://github.com/northkd/MinerU ）
        https://github.com/lewislulu/html-ppt-skill （html-ppt）
        https://github.com/davila7/claude-code-templates （doc）

  注：render-html / mermaid-diagram / figure-spec / pixel-art 已属 ARIS（见第 2.7 章），此处不重复。

  · document-SKILLs（合集，4 个）:  docx / pdf / pptx / xlsx 文档创建/编辑/分析，侧重科学计算场景
  · doc:  .docx 文档读写/创建/编辑，格式与版式保真（davila7/claude-code-templates）
  · mineru:  MinerU 将 PDF 转结构化 Markdown + JSON（含公式 LaTeX、图片、表格、版面坐标）
  · html-ppt:  HTML PPT Studio，基于模板生成多风格/布局/动画的静态 HTML 演示文稿

14、规划与记忆（5 个）
────────────────────────────────────────────────────────────
  来源：https://github.com/OthmanAdi/planning-with-files （planning-with-files ×3）
        https://github.com/SpillwaveSolutions/project-memory （project-memory）
        https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep （interview-cheatsheet，属 ARIS）

  · planning-with-files:  Manus 风格文件式规划，task_plan.md/findings.md/progress.md，支持 /clear 后会话恢复
  · planning-with-files-zh:  planning-with-files 简体中文版
  · planning-with-files-zht:  planning-with-files 繁体中文版
  · project-memory:  在 docs/project_notes/ 维护结构化项目记忆（bug+解法/架构决策/关键事实）
  · interview-cheatsheet:  针对特定 ML/LLM 主题生成长篇中文面试速查表（公式推导+从零 PyTorch 代码）（ARIS）

15、Token 优化与验证工具（6 个）
────────────────────────────────────────────────────────────
  来源：https://github.com/alexgreensh/token-optimizer （token-optimizer/coach/dashboard）
        https://github.com/opslane/opslane （verify/verify-setup）
        https://github.com/vercel-labs/skills （find-skills，`npx skills` CLI 自带，生态站 https://skills.sh/ ）

  · token-optimizer:  审计 Claude Code 配置，定位 25-38% 上下文去哪了并修复（ghost tokens）
  · token-coach:  上下文窗口教练，token 高效项目/多 agent/技能架构主动建议
  · token-dashboard:  打开 Token Optimizer 仪表盘，采集会话数据并浏览器打开
  · verify:  本地按规格验收标准验证前端改动，用 claude -p + OAuth，无额外 API 费（opslane/opslane）
  · verify-setup:  /verify 的一次性鉴权设置，从真实浏览器导入 cookie（opslane/opslane）
  · find-skills:  用户问"怎么做 X/有没有 X 技能"时，发现并安装 agent skill（vercel-labs/skills）

16、元工具（1 个）
────────────────────────────────────────────────────────────
  来源：https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep （meta-apply，与 ARIS meta-optimize 配对）

  注：meta-optimize / feishu-notify / system-profile 均已属 ARIS（见第 2 章），此处不重复。

  · meta-apply:  特权落地器，仅本技能可改技能库（LANDS 已批准的 meta-optimize / 语料审计补丁）

17、插件市场安装（~/.claude/plugins/，7 个插件）
────────────────────────────────────────────────────────────
  来源：https://github.com/anthropics/claude-plugins-official （superpowers / ralph-loop / skill-creator / typescript-lsp）
        https://github.com/OthmanAdi/planning-with-files （planning-with-files）
        https://github.com/openai/codex-plugin-cc （codex）
        https://github.com/jarrodwatts/claude-hud （claude-hud）

  · superpowers (claude-plugins-official, v6.0.3):  提供第 7 章 14 个 superpowers skill（上游 https://github.com/obra/superpowers ）
  · planning-with-files (OthmanAdi, v2.23.0):  提供第 14 章 planning-with-files 及 zh/zht 变体
  · ralph-loop (claude-plugins-official):  循环执行能力插件（原 oh-my-codex 的 ralph skill 已移除）
  · codex (openai/codex-plugin-cc, v1.0.2):  提供 codex-cli-runtime / codex-result-handling / gpt-5-4-prompting
  · skill-creator (claude-plugins-official):  提供 skill-creator（软链至 ~/.skillshub/；亦见 https://github.com/anthropics/skills ）
  · typescript-lsp (claude-plugins-official):  TypeScript LSP（非 skill）
  · claude-hud (jarrodwatts, v0.0.11):  UI 覆盖层（非 skill）

18、按来源汇总
────────────────────────────────────────────────────────────

  · MatClaw 材料计算库:            241（1 入口 + 240 workflow，44 分组）
  · ARIS 研究流程框架:             67 主线 + 68 Codex 镜像 + 8/15 审稿覆盖层（已在第 2 章）
  · 通用开发工程（superpowers 等）: 15（第 7 章）
  · 多 Agent / Codex 协作:         3（第 8 章）
  · CatGo:                         4（第 9 章）
  · Na 离子电池:                   4（第 10 章，自建）
  · 论文获取下载:                  6（第 11 章）
  · 浏览器自动化:                  3（第 12 章）
  · 文档处理可视化:                4 项 / 7 个（第 13 章，document-SKILLs 含 4）
  · 规划与记忆:                    5（第 14 章）
  · Token/验证工具:                6（第 15 章）
  · 元工具:                        1（第 16 章）

  注：本机 `~/.skillshub/` 为跨 agent 统一技能仓库（约 145 项），其中 mineru / na-ion-browser-cif / skill-creator 以软链接入 `~/.claude/skills/`，其余为各 agent 目录的副本，待逐步改为软链以实现单一来源同步。

19、来源索引（每个来源一个 GitHub 地址）
────────────────────────────────────────────────────────────

  仓库                                      地址                                                            覆盖范围
  ──────────────────────────────────────────────────────────────────────────────────────────────────────────────
  wanshuiyin/Auto-claude-code-research-in-sleep  https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep  ARIS 67 主线 + codex 镜像 + 审稿覆盖层 + meta-apply + interview-cheatsheet（fork: northkd/aris-codex-skills）
  DingyangLyu/MatClaw                       https://github.com/DingyangLyu/MatClaw                           MatClaw 241（§6）
  obra/superpowers                          https://github.com/obra/superpowers                              superpowers 14（§7）
  openai/codex-plugin-cc                    https://github.com/openai/codex-plugin-cc                        codex-cli-runtime/codex-result-handling/gpt-5-4-prompting
  OthmanAdi/planning-with-files             https://github.com/OthmanAdi/planning-with-files                 planning-with-files ×3（§14）
  appautomaton/document-SKILLs              https://github.com/appautomaton/document-SKILLs                  document-SKILLs（docx/pdf/pptx/xlsx，§13）
  davila7/claude-code-templates             https://github.com/davila7/claude-code-templates                  doc（§13）
  alexgreensh/token-optimizer               https://github.com/alexgreensh/token-optimizer                   token-optimizer/coach/dashboard（§15）
  harrymunro/nelson                         https://github.com/harrymunro/nelson                             nelson（§8）
  lackeyjb/playwright-skill                 https://github.com/lackeyjb/playwright-skill                     playwright/playwright-cli（§12）
  bexgboost/firecrawl-claude-code-skill     https://github.com/bexgboost/firecrawl-claude-code-skill         firecrawl（§12）
  lewislulu/html-ppt-skill                  https://github.com/lewislulu/html-ppt-skill                      html-ppt（§13）
  SpillwaveSolutions/project-memory         https://github.com/SpillwaveSolutions/project-memory             project-memory（§14）
  Nebutra/MinerU-Skill                      https://github.com/Nebutra/MinerU-Skill                          mineru（上游 opendatalab/MinerU；fork northkd/MinerU）
  Hello-QM/catgo-LRG                        https://github.com/Hello-QM/catgo-LRG                            catgo ×4（§9）
  VoltAgent/awesome-openclaw-skills         https://github.com/VoltAgent/awesome-openclaw-skills             openclaw paper-fetcher/scihub-paper-downloader（§11）
  leodongdong/ref-downloader-skill          https://github.com/leodongdong/ref-downloader-skill              ref-downloader（§11）
  northkd/spis-downloader-skill             https://github.com/northkd/spis-downloader-skill                 spis-downloader（§11）
  opslane/opslane                           https://github.com/opslane/opslane                               verify/verify-setup（§15）
  vercel-labs/skills                        https://github.com/vercel-labs/skills                            find-skills（§15，`npx skills` CLI 自带，生态站 https://skills.sh/ ）
  anthropics/claude-plugins-official        https://github.com/anthropics/claude-plugins-official            ralph-loop/skill-creator/typescript-lsp 插件（§17）
  anthropics/skills                         https://github.com/anthropics/skills                             skill-creator 等官方 skill（参考）
  jarrodwatts/claude-hud                    https://github.com/jarrodwatts/claude-hud                        claude-hud 插件（§17）
  自建（northkd）                           --                                                              na-ion ×4（§10）、sciencedirect-si（§11）、spis-downloader（§11）、weidu-scholar-paper-download（§11）

================================================================================
