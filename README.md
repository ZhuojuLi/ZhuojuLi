# Zhuoju Li

**从错误归因到可验证改进：多模态系统与 Agent 后训练**  
*From Failure Attribution to Verifiable Improvement: Multimodal Systems and Agent Post-Training*

多模态系统与 Agent 后训练：错误归因、轨迹回放、可验证评测。  
20G 菜单翻译与量化推理基准；PPT 生成与局部编辑回测。  
视觉代码 Agent：全参 SFT、工具行为消融与 CAD 几何验收。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/figure0-dark.svg">
  <img src="assets/figure0-light.svg" width="100%" alt="Figure 0：预算内归因 → 轨迹级回测 → 权重级干预；虚线为在研回流">
</picture>

<sub>Figure 0　实线为已实证阶段；虚线为拟议归因分流回流（在研），不代表已完成自动闭环。移动端可查看 <a href="assets/figure0-vertical-light.svg">竖版图</a>。</sub>

---

## 研究主线

串联三个阶段的核心问题不是“工具越来越多”，而是：**错在哪里，应该改哪一层，用什么证据知道改对了？**

### I · 预算内归因　<sub>技术复盘 · 源码未公开</sub>

- **20G 菜单翻译管线（单变量拆分）**：`v1.9.1 (62.63)` → `v3.0 (64.40，+1.77 工程与渲染)` → `v3.1 (66.00，+1.60 模型)`
- **故障根因与压测自愈**：定位 ORT BFCArena 碎片楔死与 vLLM V1 EngineCore 进程死亡，收敛 2560² 尺寸类并建立降级链；1G arena 极端压测 `90/90` 无未捕获异常
- **量化推理基准（Qwen2.5-7B，5 配置 × 9 workload）**：证实同一 AWQ 权重下 naive kernel 比 marlin 慢 `9.3×`；定位固定 seed 下 prefix cache 造成的基准污染（`11×`）

<sub>终分看不见过程 ↓</sub>

### II · 轨迹级回测　<sub>技术复盘 · 源码未公开</sub>

- **PPT 生成与局部编辑双层 `agent-harness`**：固定题集并发 A/B replay → 轨迹归因 → 并排看图 → 最小机制修复 → 回测门禁；`516/516` 离线单测、`195/195` 字节校验与自动增高文本框压页脚渲染越界拦截
- **`PPT-RSI` 三组件实验基线**：Generator Agent / 独立 Evaluator / Optimizer 控制器与快照隔离已就绪（`199` 项迁移测试通过），独立验证集上的大规模 RSI 搜索待运行
- **`PPTD` 科研方案（拟议）**：受控文档编辑形式化为授权支持集 $S \subseteq U$ + CP-SAT 几何约束求解 + 反例引导局部搜索

<sub>门禁不更新权重 ↓</sub>

### III · 权重级干预　<sub>公开笔记与交互展台</sub>

- **3D / 2D / CAD 视觉代码 Agent**：覆盖 Blender `bpy` / Three.js 场景、纯 Canvas 2D 物理动画与 CadQuery 多零件工业总装（如 42 实例变速箱、32 实例气动剪叉平台）
- **行为防遗忘消融**：9B 全参 SFT 揭露“通用 NLL 持平不代表行为保留”；加入 10% 通用锚点后，20 题真实 Agent 回放并行调用 `2/20 → 5/20`、空队列停机 `0/3 → 3/3`（长思考截断副作用待短锚对照）
- **确定性验收与交互展台**：BenchCAD 2.1 OCCT 几何/运动学验收、256K 四方盲测与 14 章后训练参数实战手册（共 5 套可在线交互展台）
- **在研边界**：Verifier 反例驱动的短窗 Repair-RL、256K RFT 与权重级自进化回流尚在推进，不作已完成闭环宣称

---

## 公开入口

- **交互展台总览**：[zhuojuli.github.io/3d-animation-research-notes](https://zhuojuli.github.io/3d-animation-research-notes/) — 含 Figure 0 演化图与 5 套浏览器离线可交互展品
- **研究笔记仓库**：[3d-animation-research-notes](https://github.com/ZhuojuLi/3d-animation-research-notes) — Stage III 论文精读（42 篇）、数据配方、SFT/防遗忘消融与实验复盘（191 份文档）
- **具身智能扩展**：[phanthymotus](https://github.com/ZhuojuLi/phanthymotus) — 端侧开放词表视觉检测评测（vop220）与语音交互分支（Fork）

<sub>注：数字均为内部回测或公开实验笔记口径；Stage I / II 仅保留脱敏方法论与复盘口径，不含未公开源码与业务数据。</sub>
