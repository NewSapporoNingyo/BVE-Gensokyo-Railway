# AGENTS.md - AI Agent 协作与操作指南

本文件旨在为所有在本仓库中运行、协助开发的 AI Agent（如 Pi、Codex、Cursor、Claude、Antigravity 等代码助手）提供项目背景、行为准则及操作边界规范。所有 AI Agent 在执行任务前**必须严格阅读并遵守**本规范。

---

## 1. 项目性质与背景 (Project Overview)

- **项目名称**：Gensokyo Railway Bve Trainsim 5/6 Route（BVE 幻想乡铁道，简称 GSR）
- **项目类型**：基于日本经典列车模拟器 **Bve Trainsim (BVE 5 / BVE 6)** 的虚拟铁道线路项目。
- **题材与世界观**：
  - 本项目以《东方Project》（Touhou Project）的世界观“幻想乡”为蓝本构建的架空铁道系统（例如环状线 Gensokyo Loop Line、博丽东线、旧都本线等）。
  - 路线设计与运行规则参考了日本现实铁道（特别是被部分考据认为与幻想乡现实地理相关的日本信越地区铁道系统），并在后续版本中逐步融合全球铁路技术元素。
- **技术栈与组成**：
  - **线路脚本**：BVE 专用的 Map 语法体系（曲线 `Curve`、坡度 `Gradient`、轨道 `Track`、结构物 `Structure`、信号 `Signal`、地上子 `Beacon`、车站 `Station` 等）。
  - **保安装置**：支持多种日本铁道保安装置场景（ATS-P、ATS-SN、ATS-Ps 等）。
  - **配套资源**：大量 3D 建筑/轨道结构物模型（`.x` / `.csv`）、声音资源（2D/3D 音效、车内/车站广播）、运行图（OuDia / OuDiaSecond）、线网图等。
  - **文档支持**：面向玩家与开发者的多语言技术文档（简体中文、日语、韩语、英语）。

---

## 2. AI Agent 核心职责与操作红线 (Core Directives & Boundaries)

> [!CRITICAL]
> **核心铁律**：AI Agent **仅允许用于项目相关文档的撰写、校对、格式调整与多语言翻译**。**严禁直接修改或生成仓库中的任何 BVE 地图与线路工程文件！**

### 2.1 允许的操作范围（文档与说明类工作）
AI Agent 仅可在人类开发者的明确要求下协助处理以下文件：
1. **根目录文档**：`README.md`、`AGENTS.md`、`LICENSE` 等说明文档。
2. **多语言文档与指南**（位于 `assets/`）：
   - 开发者指南：`dev.md`、`dev_zh_cn.md`、`dev_jp.md` 等。
   - 玩家指南：`player.md`、`player_zh_cn.md`、`player_jp.md` 等。
   - 语言专属自述：`README_zh_cn.md`、`README_jp.md`、`README_kr.md` 等。
3. **版本日志与开发备忘**：更新日志（Changelog）、版本发布说明、贡献指南、文件索引说明。
4. **文档翻译与校对**：在中、日、韩、英四种语言之间进行文档的准确对译与术语润色。

### 2.2 绝对禁止的操作范围（地图与核心资产文件）
**严禁 AI Agent 自主修改或覆盖以下路径下的任何内容**：
- `GSR/` 目录下的所有文件：
  - `GSR/Scenarios_GSR/map/`：所有线路脚本与配置（如 `Config_Map*.txt`、`Map*.txt`、`Main/`、`StaList/`、`SignalMap/` 等）。
  - `GSR/Scenarios_GSR/Structures.txt`、`Signals.csv`、`sound.txt`、`sound3d.txt`：核心资源索引表。
  - `GSR/Timetables/`：BVE 场景时刻表入口文件。
  - `GSR/Scenarios_GSR/Structures/`、`Signals/`、`sound/`：模型、贴图、声音与信号文件。
- `resources/` 目录中的工程源文件：
  - `diagram.oud`、`diagram.oud2`（时刻表源文件）、`*.drawio`（线网图矢量文件）、`route design/`（KMZ/路线规划文件）。
- `trains/` 目录下的列车参数与声音数据。

### 2.3 严禁 AI 编辑 BVE 地图的技术原因
1. **坐标与里程极度敏感**：BVE Map Syntax 建立在极度严格的相对里程、轨道几何和空间立体三维坐标上。
2. **高度耦合的索引体系**：`Structures.txt`、`sound.txt`、`Signals.csv` 与各个 `Map*.txt` 之间存在严密的数字/字符串键值对应关系。直接编辑极易引起键值冲突或悬空引用。
3. **缺少自动化视效测试闭环**：BVE 路线的质量高度依赖实时的 3D 视觉预览（BVE 本身或其它地图编辑器）和人类作者的综合主观评判，AI 无法在无预览闭环的情况下盲写出合格的风景布设。
4. **如需提供线路建议的正确方式**：AI Agent 若要针对线路语法或问题提供方案，**只能在聊天对话中提供只读的代码片段、数学推导或修改建议**，交由人类开发者自行测试、甄别并在本地手动采纳。

---

## 3. 其它关键注意点 (Other Precautions & Best Practices)

### 3.1 多语言一致性与专有名词规范
- **东方Project 专有名词**：涉及角色、地理、势力等名词时，必须符合东方Project的公认官方与同人译名习惯，切勿随意生造词汇。
  - 示例：博丽神社 (Hakurei Shrine / 博麗神社)、命莲寺 (Myoren Temple / Myorenji / 命蓮寺)、红魔馆 (Scarlet Devil Mansion / Komakan / 紅魔館)、守矢神社 (Moriya Shrine / 守矢神社)、雾之湖 (Mist Lake / Kirinoko / 霧の湖) 等。
- **铁道专业术语**：中、日、英术语需准确对应：
  - 如：超高（Cant / カント）、闭塞（Block / 閉塞）、现示（Aspect / 現示）、一人控制/单人运转（One-man operation / ワンマン運転）、ATS-P（自动列车停止装置 P型）、ATS-SN、ATS-Ps 等。
- **跨语言文档同步**：当人类开发者更新了某一语言的文档（如 `dev_zh_cn.md`）后，若被指派同步其他语言文档，应严格保持结构对应，确保技术细节不遗漏、不走样。

### 3.2 文本编码与换行符 (Encoding & Line Endings)
- **文档文件**：所有 Markdown (`.md`) 文件必须使用 **UTF-8 编码（无 BOM）**。
- **BVE 遗留文件读取注意事项**：如果为了编写文档需要阅读参考 `GSR/` 中的文件，需注意许多 BVE 传统配置文件使用 `Shift_JIS` (CP932) 或包含 UTF-8 BOM。**只读即可，绝不能重新写回**，防止发生字符集破坏或乱码。
- **换行符**：建议遵循 Windows CRLF（`\r\n`）或仓库既有风格，避免产生无意义的全文 diff。

### 3.3 知识产权与二次创作准则 (Copyright & Licensing)
- **东方Project 二次创作规约**：本项目是基于上海爱丽丝幻乐团（Team Shanghai Alice / ZUN）《东方Project》的二次创作，必须始终尊重并遵循官方的二次创作指南。
- **本项目许可证**：本项目自有原创内容采用 **MIT License**。在编写任何对外说明时需强调其适用范围与免责声明。
- **第三方素材归属与许可**：线路中包含大量日本 BVE 社区借用的列车模型、建筑素材包（如 GeneralStr、かんたんのゆめ、FCS_TM 信号、タピオカ丸、E127 车体等），均各自拥有作者版权与特定许可证（如 CC BY-NC 等）。
  - 在编写或整理素材清单时，必须**完整保留作者名与引用来源链接**。
  - 严禁在文档中将第三方专有资产宣称为本项目独有。

### 3.4 Git 提交与格式规范 (Git Hygiene)
- 若修改了文件，只提供必要的提交信息，绝不自动执行Git提交。
- 文档修改的提交信息（Commit Message）应清晰明了，推荐遵循 Conventional Commits 规范，例如：
  - `docs: 更新中文开发者指南关于ATS-P信号配置的说明`
  - `docs: 同步 player_jp.md 与 player_zh_cn.md 的车站信息`
- 尊重已有文档的排版结构，非必要情况下不要大范围重构已有段落的格式或标点习惯。
