# 文字图像超分辨率（Text Image Super-Resolution, TextSR）论文总结索引

> 本 wiki 系统整理并精读了 **2024–2026 年（近两年）文字图像超分辨率方向的论文**，每篇配有一份详尽的中文总结，统一覆盖：主要贡献、模型结构、训练方法与数据来源、实验结果与消融、总结与思考。

- **收录总数**：24 篇（其中 2024：9 篇、2025：12 篇、2026：3 篇）。
- **范围界定**：场景文字图像超分（STISR）、文档/中文/手写文字图像超分、车牌文字超分，以及以“恢复可读文字”为目标的文字感知复原。
- **每篇总结格式**：① 基本信息 ② 研究背景与动机 ③ 主要贡献 ④ 方法详解（架构/模块/损失） ⑤ 训练方法（数据/策略/实现） ⑥ 实验与结果 ⑦ 总结与思考。

---

## 一、按年份索引

### 2024 年（含 2023 末提交、2024 正式发表的预印本）

| 方法 | 中文标题 | 英文标题 | venue | 链接 |
| --- | --- | --- | --- | --- |
| TextDiff | TextDiff：掩码引导的残差扩散模型用于场景文字图像超分辨率 | TextDiff: Mask-Guided Residual Diffusion Models for Scene Text Image Super-Resolution | ACM MM 2023 | [2308.06743_textdiff.md](2024/2308.06743_textdiff.md) |
| TCDM | 基于文本条件扩散模型的场景文字图像超分辨率 | Scene Text Image Super-resolution based on Text-conditional Diffusion Models | IEEE/CVF Winter Conference on Applications of Computer Vision | [2311.09759_tcdm.md](2024/2311.09759_tcdm.md) |
| RGDiffSR | 识别引导的扩散模型用于场景文字图像超分辨率 | Recognition-Guided Diffusion Model for Scene Text Image Super-Resolution | arXiv | [2311.13317_rgdiffsr.md](2024/2311.13317_rgdiffsr.md) |
| PEAN | PEAN：基于扩散的先验增强注意力网络用于场景文字图像超分辨率 | PEAN: A Diffusion-Based Prior-Enhanced Attention Network for Scene Text Image Super-Resolution | ACM MM 2024 | [2311.17955_pean.md](2024/2311.17955_pean.md) |
| DiffTSR | 基于扩散模型的盲文字图像超分辨率 | Diffusion-based Blind Text Image Super-Resolution | CVPR 2024 | [2312.08886_difftsr.md](2024/2312.08886_difftsr.md) |
| ESG-STISR | 基于语义引导的高效场景文字图像超分辨率 | Efficient Scene Text Image Super-resolution with Semantic Guidance | ICASSP 2024 | [2403.13330_esg-stisr.md](2024/2403.13330_esg-stisr.md) |
| DocSR-Single | 任务驱动的文档扫描件单图超分辨率重建 | Task-driven Single-Image Super-Resolution Reconstruction of Document Scans | 被 FedCSIS 2024 | [2407.08993_docscan-single.md](2024/2407.08993_docscan-single.md) |
| LP-Layout | 增强车牌超分辨率：一种布局感知与字符驱动的方法 | Enhancing License Plate Super-Resolution: A Layout-Aware and Character-Driven Approach | 图形、模式与图像会议 | [2408.15103_lp-layout.md](2024/2408.15103_lp-layout.md) |
| OMMG | 一模两用：通过迭代互导协同识别与复原低分辨率场景文字图像 | One Model for Two Tasks: Cooperatively Recognizing and Recovering Low-Resolution Scene Text Images by Iterative Mutual Guidance | arXiv 预印本 | [2409.14483_ommg.md](2024/2409.14483_ommg.md) |

### 2025 年

| 方法 | 中文标题 | 英文标题 | venue | 链接 |
| --- | --- | --- | --- | --- |
| LP-EmbedSim | 基于嵌入相似度引导的车牌超分辨率 | Embedding Similarity Guided License Plate Super Resolution | arXiv 预印本 | [2501.01483_lp-embed.md](2025/2501.01483_lp-embed.md) |
| Boost-Diff | 面向泛化真实场景的扩散式文字图像超分模型增强 | Boosting Diffusion-Based Text Image Super-Resolution Model Towards Generalized Real-World Scenarios | arXiv 预印本，2025 年 3 月 10 日首次提交 | [2503.07232_boost-diff.md](2025/2503.07232_boost-diff.md) |
| NCAP | NCAP：基于非类别先验的场景文字图像超分辨率 | NCAP: Scene Text Image Super-Resolution with Non-CAtegorical Prior | WACV 2025 | [2504.00410_ncap.md](2025/2504.00410_ncap.md) |
| LP-Bench | 面向真实场景的车牌超分辨率推进：数据集与基准 | Toward Advancing License Plate Super-Resolution in Real-World Scenarios: A Dataset and Benchmark | arXiv 预印本提交于 2025 年 5 月 9 日 | [2505.06393_lp-bench.md](2025/2505.06393_lp-bench.md) |
| JLHT-Mask | 基于多重掩码策略的低层级与高层级文字表征联合学习 | Joint Low-level and High-level Textual Representation Learning with Multiple Masking Strategies | arXiv 预印本，提交于 2025 年 5 月 11 日 | [2505.06855_jlht-mask.md](2025/2505.06855_jlht-mask.md) |
| TextSR-OCR | TextSR：基于多语言 OCR 引导的扩散超分辨率 | TextSR: Diffusion Super-Resolution with Multilingual OCR Guidance | arXiv 预印本，2505.23119，提交于 2025 年 5 月 29 日 | [2505.23119_textsr-ocr.md](2025/2505.23119_textsr-ocr.md) |
| TADiSR | 基于联合分割解码器的扩散模型文字感知真实世界图像超分辨率 | Text-Aware Real-World Image Super-Resolution via Diffusion Model with Joint Segmentation Decoders | arXiv 预印本 | [2506.04641_ta-jsd.md](2025/2506.04641_ta-jsd.md) |
| DocSR-RealWorld | 面向任务驱动的真实世界文档扫描件超分辨率 | Task-driven Real-world Super-resolution of Document Scans | arXiv 预印本 | [2506.06953_docscan-realworld.md](2025/2506.06953_docscan-realworld.md) |
| TAIR | 基于扩散模型的文字感知图像复原 | Text-Aware Image Restoration with Diffusion Models | arXiv 预印本，2025 年 6 月 11 日提交 | [2506.09993_tair.md](2025/2506.09993_tair.md) |
| Chinese-GSP | 面向中文文字图像超分辨率的增强型生成式结构先验 | Enhanced Generative Structure Prior for Chinese Text Image Super-resolution | arXiv 预印本 | [2508.07537_chinese-gsp.md](2025/2508.07537_chinese-gsp.md) |
| TIGER | 先复原文字，后增强图像：基于字形结构引导的两阶段场景文字图像超分辨率 | Restore Text First, Enhance Image Later: Two-Stage Scene Text Image Super-Resolution with Glyph Structure Guidance | arXiv 预印本，2025 年 10 月 24 日提交 | [2510.21590_restore-first-tiger.md](2025/2510.21590_restore-first-tiger.md) |
| GLYPH-SR | GLYPH-SR：能否兼得高质量图像超分与高保真文字恢复？基于视觉语言模型引导的潜在扩散 | GLYPH-SR: Can We Achieve Both High-Quality Image Super-Resolution and High-Fidelity Text Recovery via VLM-guided Latent Diffusion Model? | arXiv 预印本，提交于 2025 年 10 月 30 日 | [2510.26339_glyph-sr.md](2025/2510.26339_glyph-sr.md) |

### 2026 年

| 方法 | 中文标题 | 英文标题 | venue | 链接 |
| --- | --- | --- | --- | --- |
| TEXTS-Diff | TEXTS-Diff：面向真实场景文字图像超分辨率的文字感知扩散模型 | TEXTS-Diff: TEXTS-Aware Diffusion Model for Real-World Text Image Super-Resolution | arXiv 预印本，提交于 2026 年 1 月 24 日 | [2601.17340_texts-diff.md](2026/2601.17340_texts-diff.md) |
| DualTSR | DualTSR：用于场景文字图像超分辨率的统一双扩散 Transformer | DualTSR: Unified Dual-Diffusion Transformer for Scene Text Image Super-Resolution | arXiv 预印本，2026 年 3 月 15 日提交 | [2603.14207_dualtsr.md](2026/2603.14207_dualtsr.md) |
| PRISM | PRISM：面向扩散式文字图像超分的先验修正与不确定性感知结构建模 | PRISM: Prior Rectification and Uncertainty-Aware Structure Modeling for Diffusion-Based Text Image Super-Resolution | arXiv 预印本 | [2605.13027_prism.md](2026/2605.13027_prism.md) |

---

## 二、按技术路线索引

> 不少方法跨多条路线（如“扩散 + 文本先验 + 识别引导”），此处按**最主要技术特征**归类，交叉特征见备注。

### 扩散模型类（Diffusion-based）（10 篇）

| 方法 | venue | 链接 | 备注 |
| --- | --- | --- | --- |
| TextDiff | ACM MM 2023 | [2308.06743_textdiff.md](2024/2308.06743_textdiff.md) | 掩码引导的扩散式 STISR（早期扩散方法，2023） |
| TCDM | IEEE/CVF Winter Conference on Applications of Computer Vision | [2311.09759_tcdm.md](2024/2311.09759_tcdm.md) | 文本条件扩散模型（text-conditional DM） |
| RGDiffSR | arXiv | [2311.13317_rgdiffsr.md](2024/2311.13317_rgdiffsr.md) | 识别引导的扩散模型 |
| DiffTSR | CVPR 2024 | [2312.08886_difftsr.md](2024/2312.08886_difftsr.md) | 图像扩散+文本扩散双链协同（MoM），中文盲超分 |
| Boost-Diff | arXiv 预印本，2025 年 3 月 10 日首次提交 | [2503.07232_boost-diff.md](2025/2503.07232_boost-diff.md) | 面向真实场景的扩散式文字超分（ResShift 先验） |
| TextSR-OCR | arXiv 预印本，2505.23119，提交于 2025 年 5 月 29 日 | [2505.23119_textsr-ocr.md](2025/2505.23119_textsr-ocr.md) | 多语种 OCR 引导的扩散超分 |
| GLYPH-SR | arXiv 预印本，提交于 2025 年 10 月 30 日 | [2510.26339_glyph-sr.md](2025/2510.26339_glyph-sr.md) | VLM 引导的潜扩散，兼顾画质与文字保真 |
| TEXTS-Diff | arXiv 预印本，提交于 2026 年 1 月 24 日 | [2601.17340_texts-diff.md](2026/2601.17340_texts-diff.md) | TEXTS 语义锚 + 单步扩散的真实世界文字超分 |
| DualTSR | arXiv 预印本，2026 年 3 月 15 日提交 | [2603.14207_dualtsr.md](2026/2603.14207_dualtsr.md) | 统一双扩散 Transformer |
| PRISM | arXiv 预印本 | [2605.13027_prism.md](2026/2605.13027_prism.md) | 流匹配先验修正 + 不确定性感知结构建模，单步扩散 |

### 文本先验 / Transformer·CNN 骨干类（Prior-guided Backbone）（3 篇）

| 方法 | venue | 链接 | 备注 |
| --- | --- | --- | --- |
| PEAN | ACM MM 2024 | [2311.17955_pean.md](2024/2311.17955_pean.md) | 先验增强注意力网络（含扩散式先验生成） |
| NCAP | WACV 2025 | [2504.00410_ncap.md](2025/2504.00410_ncap.md) | 非类别文本先验（Non-Categorical Prior），CVPR2025 |
| TIGER | arXiv 预印本，2025 年 10 月 24 日提交 | [2510.21590_restore-first-tiger.md](2025/2510.21590_restore-first-tiger.md) | 先复原文字后增强图像，两阶段+字形结构引导 |

### 识别·语义·表征引导类（Recognition / Semantic-guided）（3 篇）

| 方法 | venue | 链接 | 备注 |
| --- | --- | --- | --- |
| ESG-STISR | ICASSP 2024 | [2403.13330_esg-stisr.md](2024/2403.13330_esg-stisr.md) | 语义引导的高效轻量 STISR |
| OMMG | arXiv 预印本 | [2409.14483_ommg.md](2024/2409.14483_ommg.md) | 识别与复原迭代互导，一模型双任务 |
| JLHT-Mask | arXiv 预印本，提交于 2025 年 5 月 11 日 | [2505.06855_jlht-mask.md](2025/2505.06855_jlht-mask.md) | 多掩码策略的低/高层文本表征学习 |

### 文档与中文文字类（Document / Chinese Text）（3 篇）

| 方法 | venue | 链接 | 备注 |
| --- | --- | --- | --- |
| DocSR-Single | 被 FedCSIS 2024 | [2407.08993_docscan-single.md](2024/2407.08993_docscan-single.md) | 单图文档扫描超分 |
| DocSR-RealWorld | arXiv 预印本 | [2506.06953_docscan-realworld.md](2025/2506.06953_docscan-realworld.md) | 任务驱动的真实文档扫描超分 |
| Chinese-GSP | arXiv 预印本 | [2508.07537_chinese-gsp.md](2025/2508.07537_chinese-gsp.md) | 中文文字增强生成结构先验 |

### 车牌文字类（License Plate Text）（3 篇）

| 方法 | venue | 链接 | 备注 |
| --- | --- | --- | --- |
| LP-Layout | 图形、模式与图像会议 | [2408.15103_lp-layout.md](2024/2408.15103_lp-layout.md) | 版面感知、字符驱动的车牌超分 |
| LP-EmbedSim | arXiv 预印本 | [2501.01483_lp-embed.md](2025/2501.01483_lp-embed.md) | 嵌入相似度引导的车牌超分 |
| LP-Bench | arXiv 预印本提交于 2025 年 5 月 9 日 | [2505.06393_lp-bench.md](2025/2505.06393_lp-bench.md) | 真实车牌超分数据集与基准 |

### 文字感知复原与基准类（Text-aware Restoration / Benchmark）（2 篇）

| 方法 | venue | 链接 | 备注 |
| --- | --- | --- | --- |
| TADiSR | arXiv 预印本 | [2506.04641_ta-jsd.md](2025/2506.04641_ta-jsd.md) | 文本感知注意力+联合分割解码的真实世界超分 |
| TAIR | arXiv 预印本，2025 年 6 月 11 日提交 | [2506.09993_tair.md](2025/2506.09993_tair.md) | 文字感知图像复原与基准（缓解文字幻觉） |

---

## 三、范围说明：相关但未单独收录

以下方向与文字图像超分相关，但**不属于“超分文字图像”的核心范畴**，故未单独成文（仅在此备注）：

- **以文本作为 prompt 的通用图像超分**：如 *Image Super-Resolution with Text Prompt Diffusion*（PromptSR, arXiv:2311.14282）、*CLIP-SR*（arXiv:2412.11609）——文本仅作条件，目标非“文字区域”。
- **文字图像修复（inpainting）/ 去模糊**：如 *Text Image Inpainting via Global Structure-Guided Diffusion*（arXiv:2401.14832）、*Hybrid CNN-ViT for Motion-Blurred Scene Text Restoration*（arXiv:2511.06087）——任务为补全/去模糊而非超分。
- **文本到视频/图像生成类超分**：如 *Inflation with Diffusion*（文本到视频 SR, arXiv:2401.10404）、*Yuan-TecSwin*（文本条件图像合成, arXiv:2512.16586）、*VOSR*（通用生成式 SR, arXiv:2604.03225）。
- **2024 年以前的经典工作**：TextZoom、TSRN/TBSRN、TPGSR、TATT、C3-STISR、DPMN（2023）、LEMMA（2023）、MARCONet（CVPR2023）等，作为背景在各篇“研究背景”中被引用。


_最后更新：2026-05-31。_
