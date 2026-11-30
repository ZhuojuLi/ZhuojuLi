<div align="center">
  <a href="https://zhuojuli.github.io/">
    <img src="./assets/hero.svg" alt="Zhuoju Li — From failure to evidence. 3D and visual-code Agent post-training." width="100%" />
  </a>
</div>

<p align="center">
  <a href="https://zhuojuli.github.io/"><strong>ENGINEERING PORTFOLIO</strong></a> ·
  <a href="https://github.com/ZhuojuLi/3d-animation-research-notes">RESEARCH NOTES</a> ·
  <a href="https://zhuojuli.github.io/#proof">VISUAL PROOF</a> ·
  <a href="https://github.com/ZhuojuLi?tab=repositories">ALL REPOSITORIES</a>
</p>

<p align="center">
  <strong>第四范式 · Tech Lead｜3D / 视觉代码 Agent 后训练方向负责人</strong><br />
  <sub>2025.09 — 至今 · 匹兹堡大学 M.S.（2023—2025） · 厦门大学 B.S.</sub>
</p>

## 01 / AGENT POST-TRAINING

### 把「会生成代码」推进到「能交付可验证的产物」。

围绕 **3D / 2D / CAD 视觉代码 Agent**，个人贯通任务搜索、难度分层、数据清洗、DeepSeek 高难长程轨迹蒸馏、确定性评测与多卡全参训练。核心不是堆更长的轨迹，而是定位模型在哪一步失手，再用受控实验决定什么数据值得进入下一轮训练。

<a href="https://github.com/ZhuojuLi/3d-animation-research-notes/blob/main/3d-animation-agent/reports/exp-24h-20261129/REPORT.md">
  <img src="./assets/post-training-evidence.svg" alt="9B controlled ablation evidence: context recipe, full-parameter SFT, and general anchors" width="100%" />
</a>

| 链路 | 实际拆解 |
| --- | --- |
| **任务与数据** | Frontier v3.0 高难 2D / CAD 任务与分类树；长程轨迹按难度组织。HCPF-Lite 切分保持 **100% 监督 token 守恒**，通用锚点塞入 packing 尾隙而非增加训练步数。 |
| **确定性验收** | OCCT 几何干涉与运动学、无头 WebGL / 浏览器错误、固定 `core20` 沙盒与通用行为 Live 评测分开看，避免一个总分掩盖关键退化。 |
| **训练决策** | 受控对照推翻直接硬训 384K 的默认路线，优先复核 **256K Native + HCPF-Lite + 全参 SFT**，需要超长上下文时在推理期挂载 Static YaRN 1.5×。 |
| **负结果也入库** | 有界 Loss 加权 Mini-A/B 未显示收益；10% 通用锚点虽修复工具行为，也暴露 coding / JSON 长思考截断。失败结论同样进入下一轮数据门禁。 |

> **CURRENT / 27B RECIPE VALIDATION**<br />
> 当前推进 27B 端数据配方与效果验证，目标对标并挑战 Qwen-Max；通过几何、视觉与行为门禁后，再等比例放大参与 120B+ 后训练。9B 结果用于筛选路线，不冒充 27B 端到端视觉胜率。

**[阅读 24 小时三组核心实验](https://github.com/ZhuojuLi/3d-animation-research-notes/blob/main/3d-animation-agent/reports/exp-24h-20261129/REPORT.md)** · [机器可读结果](https://github.com/ZhuojuLi/3d-animation-research-notes/blob/main/3d-animation-agent/reports/exp-24h-20261129/result.json) · [191 份研究、工程与实验记录](https://github.com/ZhuojuLi/3d-animation-research-notes)

## 02 / PPTD DOCUMENT AGENT

### 让模型决定「改什么」，让结构化系统保证「什么不能坏」。

多数 AI PPT 系统擅长从零新建，却容易在存量文稿编辑时重写整页、静默改动原数据。这里把 **PPTD 元素级中间表示**作为可寻址操作边界，将新建、扩页、缩页、换主题、脏稿重塑与局部修改统一到同一套工程语义上。

| 层 | 解决的问题 |
| --- | --- |
| **Inner Agent Runtime** | 多轮工具循环、会话恢复、PPTD 与原生 PPTX 双向转换；`edit_ops` / `expand_plan` / `shrink_compose` 分别处理受控编辑与页数变化。 |
| **Real Render Gate** | 不只看静态 JSON：导出后经 PDF / 页面图检查文字越界、遮挡与容器归属，并将 `.page / elementId` 反馈定位回可修复元素。 |
| **Outer Evidence Harness** | 固定回归题集、并发 A/B replay、逐步轨迹与行为指标、视觉并排图和 backtest，把「终稿不好看」拆成可归因、可回放的失败。 |
| **PPT-RSI Baseline** | 独立评测器、快照隔离优化控制器与 JSON Schema 契约已就绪；明确仍是实验基线，不宣称已完成大规模真实模型自动搜索。 |

<a href="https://zhuojuli.github.io/#proof">
  <img src="./assets/pptd-proof.png" alt="PPTD 第 4 页真实重塑前后对照：从重叠图形到统一栅格" width="100%" />
</a>

<sub>真实渲染第 4 页特写：从多边形重叠与层级失控，到统一栅格、色彩与信息层级；完整 10 页保留原业务数据，并统一为深海蓝 × 琥珀橙视觉体系。</sub>

<details>
<summary><strong>查看 10 页完整前后对照</strong></summary>

<table>
  <tr>
    <td width="50%" valign="top">
      <p><code>BEFORE / 10-PAGE INPUT</code></p>
      <a href="https://zhuojuli.github.io/#proof"><img src="./assets/pptd-before.jpg" alt="PPTD 重塑前的 10 页原始文稿" width="100%" /></a>
    </td>
    <td width="50%" valign="top">
      <p><code>AFTER / PPTD REBUILD</code></p>
      <a href="https://zhuojuli.github.io/#proof"><img src="./assets/pptd-after.jpg" alt="PPTD 重塑后的 10 页数字化转型汇报" width="100%" /></a>
    </td>
  </tr>
</table>

</details>

**7 套场景风格包源码 · 500 项核心离线测试 + 158 项 RSI 离线测试 · 创建链冻结守卫**

<a href="https://zhuojuli.github.io/#proof"><img src="./assets/pptd-dunhuang.jpg" alt="PPTD 生成的拾色敦煌 11 页文化策展文稿" width="100%" /></a>
<p align="center"><sub>文化策展 /《拾色敦煌》：壁画摄影、矿物色卡、空间分区与观众动线，而非重复套用商务模板。</sub></p>

<a href="https://zhuojuli.github.io/#proof"><img src="./assets/pptd-motus.jpg" alt="PPTD 生成的 PhanthyMotus 12 页暗黑发布会文稿" width="100%" /></a>
<p align="center"><sub>科技发布 / PhanthyMotus：曜石黑舞台与高饱和橙色指标，同一结构化引擎输出完全不同的视觉语言。</sub></p>

**[打开 PPT Agent Harness](https://github.com/ZhuojuLi/ppt-agent-harness)** · [架构开发地图](https://github.com/ZhuojuLi/ppt-agent-harness/blob/main/docs/ARCHITECTURE.md) · [查看完整视觉证据](https://zhuojuli.github.io/#proof)

## 03 / ENGINEERING UNDER CONSTRAINTS

<table>
  <tr>
    <td width="50%" valign="top">

### Menu Serving
`20 GiB · OCR + LLM + PIXEL RESTORATION`

把 PP-OCRv6、7B LoRA / AutoRound INT4、vLLM 与原图排版回填放进同一显存预算，并修复 ORT BFCArena 混合尺寸碎片和 vLLM 子进程显存累加问题。

- **90/90**：1G arena 极端压测无未捕获异常
- **9.3×**：同一份 AWQ 权重，仅将 naive kernel 切为 Marlin，单流吞吐从 **20.6 → 192.6 tok/s**（prompt 1024 / C=1）
- **5 × 9 / 56 runs**：五种精度配置 × 九组 workload，另定位 prefix cache 造成的基准污染

**[服务与复现脚本](https://github.com/ZhuojuLi/menu-serving)** · [完整量化基准](https://github.com/ZhuojuLi/menu-serving/blob/main/quantization-benchmark/README.md)

   </td>
   <td width="50%" valign="top">

### PhanthyMotus / VOP
`220 CLASSES · JETSON · TENSORRT`

面向端侧开放词表检测，把词表导出、产品 TensorRT 路径回放与逐图错例审核连成一套评测闭环，而不是只比较离线模型分数。

- **IoU ≥ 0.7 + 一对一匹配**：exact name、micro F1、逐类与来源分组
- **产品口径回放**：保留未舍入候选，单独模拟 bbox / confidence 舍入，避免阈值扫描失真
- **语音交互扩展**：Xiaoyou 04 分支固定 ARM 前端依赖，并约束 PCM delivery lead，避免跨语句累积

**[VOP 公共分支](https://github.com/ZhuojuLi/phanthymotus/tree/pr/vop-b6-modelscope-20261113)** · [语音集成分支](https://github.com/ZhuojuLi/phanthymotus/tree/dev/tts-xiaoyou04-submit-20261109)

   </td>
  </tr>
</table>

---

<div align="center">
  <h3>RESEARCH IS ONLY USEFUL WHEN IT CHANGES THE NEXT DECISION.</h3>
  <a href="https://zhuojuli.github.io/"><strong>进入个人主站，查看完整工程现场 →</strong></a>
  <br /><br />
  <sub>TASK MINING · TRAJECTORY DISTILLATION · DETERMINISTIC EVALUATION · FULL-PARAMETER SFT · CONTROLLED DELIVERY</sub>
</div>
