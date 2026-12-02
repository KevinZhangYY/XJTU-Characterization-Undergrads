# 从寻峰到全谱精修 | From peak finding to Rietveld refinement

[中文方法指南](https://ai4mse.org/xrd/guide?lang=zh-CN&utm_source=github&utm_medium=referral&utm_campaign=xrd_methods) · [English methods guide](https://ai4mse.org/xrd/guide?lang=en&utm_source=github&utm_medium=referral&utm_campaign=xrd_methods)

## 中文｜从差谱决定下一步

寻峰回答的是“哪里有峰”；Rietveld 精修检验的是“给定结构和仪器模型能否解释整条谱”。开始前，准备单条粉末衍射谱（2θ，单位为度；对应强度），记录辐射源、测量几何、样品名义组成。已有部分物相的 CIF 时，可以同时上传 CIF 并描述其他候选相。若仪器 RAW 变体无法识别，应从仪器软件导出两列 CSV 或 XY，不要只改扩展名。

**读谱练习：** 假设两个试算使用同一谱、角度范围和权重，Rwp 从 18% 降到 14%，但低角区仍有连续的宽残差。第二个结构一定更接近真实样品吗？不一定。先看观测谱、计算谱和差谱，再决定做哪一项单因素对照。这里的数值仅为教学假设，不是实测结果。

| 差谱线索 | 可以先做的对照 |
|---|---|
| 多条峰两侧出现相反符号的残差 | 核对辐射、零点和峰位，再检验晶胞变化。 |
| 峰中心拟合较好，两翼却系统失配 | 在相同背景条件下比较峰形或仪器展宽。 |
| 峰位吻合，但某一组反射的相对强度持续偏离 | 分开检验择优取向与结构模型；不能只凭一条峰调整占位。 |
| 宽残差跨过多条窄峰 | 对照背景与宽散射模型；宽峰本身不足以证明非晶相。 |

**工具与费用：** 衍析 Diffra 的[在线工作台](https://ai4mse.org/xrd?lang=zh-CN&utm_source=github&utm_medium=referral&utm_campaign=xrd_methods)可按样品描述检索 COD 起始结构，用 GSAS-II 进行全谱试算，并在账户内查看拟合曲线和报告。公开指南免费，无需账户；提交云端精修为每次人民币 6.99 元。此工具为独立服务，并非课程必需。

## English | Choose the next test from the difference profile

Peak finding asks *where the reflections are*. Rietveld refinement asks whether a structural and instrumental model accounts for the **whole pattern**. Prepare one powder pattern with 2θ in degrees and the corresponding intensities. Record the radiation, geometry and nominal composition. You can supply CIFs for some phases and describe other candidates in the same submission. If a RAW variant is not recognized, export two-column CSV or XY from the instrument software; renaming the file does not convert it.

**Reading exercise:** Two trials use the same pattern, angular range and weights. Rwp falls from 18% to 14%, but a broad low-angle residual remains. Is the second structure necessarily closer to the specimen? No. Compare observed, calculated and difference profiles, then change one assumption at a time. These numbers illustrate a question; they are not experimental results.

| Difference-profile clue | A useful control |
|---|---|
| Opposite-sign residuals flank several peaks | Check radiation, zero offset and peak positions before varying the cell. |
| Peak centers fit but tails are systematically mismatched | Compare profile or instrumental broadening models at fixed background. |
| Positions agree but one family of relative intensities does not | Test preferred orientation separately from the structural model. One reflection cannot establish an occupancy. |
| A broad residual extends across several narrow peaks | Compare background and broad-scattering models. A hump alone does not establish an amorphous phase. |

**Tool and cost:** The [Diffra workbench](https://ai4mse.org/xrd?lang=en&utm_source=github&utm_medium=referral&utm_campaign=xrd_methods) can search the Crystallography Open Database for starting structures, run GSAS-II trials, and return fitted profiles and a report in your account. The public guide is free and requires no sign-in. Submitting a cloud refinement costs CNY 6.99 per run. This is an independent, optional service.
