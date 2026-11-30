# ZhuojuLi

**第四范式 · Tech Lead｜3D / 视觉代码 Agent 后训练方向负责人**（`2025.09 — 至今`）  
匹兹堡大学（`2023—2025` · M.S.）· 厦门大学（B.S.）

### 3D / 视觉代码 Agent 后训练：从造数到权重，端到端负责
- **27B → 120B+ 扩容路线（推进中）**：个人贯通任务搜索、难度分层、数据清洗与 DeepSeek 高难长程轨迹蒸馏、确定性评测与多卡全参训练；当前正推进 27B 端数据配方与效果验证（目标对标并挑战 Qwen-Max），过关后等比例放大参与 120B+ 后训练。
- **前期行为消融**：9B 256K 全参消融定位「通用 NLL 持平但工具行为退化」现象，加入 10% 通用锚点将并行工具调用由 `2/20 → 5/20`、空队列干净停机由 `0/3 → 3/3`。

### 文档 Agent：让局部编辑止于局部
- **PPTD 元素级 IR × 双层 Harness**：跳过纯提示词与脆弱的 SVG 路线，以可寻址元素替代整页复写，避免跨页移动或局部修改时将无关正文回喂模型引发静默篡改；配合固定题集并发回放与渲染越界门禁（`500 + 158` 项离线单测全绿）。
- **实测对照**：[同题 10 页整稿与元素级局部编辑渲染对比 →](https://zhuojuli.github.io/#proof)

### 公开工程
- **[3d-animation-research-notes](https://github.com/ZhuojuLi/3d-animation-research-notes)** — 3D / 2D / CAD 视觉代码后训练笔记、数据配方与消融复盘（191 份文档、42 篇论文精读）
- **[ppt-agent-harness](https://github.com/ZhuojuLi/ppt-agent-harness)** — PPTD 结构化编辑 Agent、双层 Harness 迭代套件、渲染越界门禁与三组件 PPT-RSI 基线
- **[phanthymotus](https://github.com/ZhuojuLi/phanthymotus)** — 具身智能端侧开放词表视觉检测复现基准（`vop220`）与语音交互分支
- **[menu-serving](https://github.com/ZhuojuLi/menu-serving)** — Qwen2.5-7B `5×9` 量化成本矩阵（AWQ 内核差 `9.3×`、Prefix Cache `11×`）与 20G 极限 OOM 自愈服务（`90/90`）

> 个人工程主站与 PPTD 实测对照 → **[zhuojuli.github.io](https://zhuojuli.github.io/)**
