# ZhuojuLi

**第四范式 · Tech Lead｜3D / 视觉代码 Agent 后训练方向负责人**（`2025.09 — 至今`）  
匹兹堡大学（M.S.）· 厦门大学（B.S.）

### 3D / 视觉代码 Agent 后训练：从造数到权重，端到端负责
- **27B → 120B+ 扩容路线**：个人贯通任务搜索、难度分层、数据清洗与 DeepSeek 高难长程轨迹蒸馏、确定性评测与多卡全参训练；先在 27B 验收配方以对标并超越 Qwen-Max，过关后等比例放大参与 120B+ 后训练。
- **可验收的训练增益**：真实 300 题综合评测零失败、对基座净胜；9B 256K 全参消融验证 10% 通用锚点防遗忘（并行工具调用 `2/20 → 5/20`，空队列干净停机 `0/3 → 3/3`）。

### 文档 Agent：让局部编辑止于局部
- **PPTD 元素级 IR × 双层 Harness**：跳过纯提示词与脆弱的 SVG 路线，以可寻址元素替代整页复写，配合固定题集并发回放与渲染越界门禁（`500 + 158` 项离线单测全绿）。
- **盲测成绩**：对标豆包盲评 **`17/20` 不败**，对标 Kimi 盲评 **`13/20` 不败**。

### 公开工程与在线展台
- **[3d-animation-research-notes](https://github.com/ZhuojuLi/3d-animation-research-notes)** — 3D / 2D / CAD 视觉代码后训练笔记（191 份文档、42 篇精读）与 [5 套浏览器交互展台](https://zhuojuli.github.io/3d-animation-research-notes/)
- **[ppt-agent-harness](https://github.com/ZhuojuLi/ppt-agent-harness)** — PPTD 结构化编辑 Agent、双层 Harness 迭代套件、渲染门禁与三组件 PPT-RSI 基线
- **[phanthymotus](https://github.com/ZhuojuLi/phanthymotus)** — 具身智能端侧开放词表视觉检测复现基准（`vop220`）与语音交互分支
- **[menu-serving](https://github.com/ZhuojuLi/menu-serving)** — Qwen2.5-7B `5×9` 量化成本矩阵（AWQ 内核差 `9.3×`、Prefix Cache `11×`）与 20G 极限 OOM 自愈服务（`90/90`）

> 个人工程主站与交互展台 → **[zhuojuli.github.io](https://zhuojuli.github.io/)**
