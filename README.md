# make-paper-cards

用于实证公司金融论文阅读与入门博士研讨课备课的 Codex 技能。将用户提供的论文整理为**中文、英文两套独立的知识卡片演示文稿和完整 Markdown 文档**，重点帮助教师与学生理解数据构建、计量方法及证据链，并规划论文复现。

## 项目解决什么问题

阅读实证论文时，数据来源、样本筛选、变量定义和识别细节往往分散在正文、表注、脚注及附录中。普通摘要难以回答备课和复现需要的问题：

- 论文实际用了哪些数据集？每个来源提供什么信息，如何合并、筛选并形成各项回归样本？
- 每种方法为什么使用？系数依靠什么变异识别，需要哪些假设，作者实际报告了哪些检验？
- 每张正文表回答什么问题？统计与经济显著性如何解释，结果有哪些例外或限制？

本技能把这些信息整理成相互关联、可追溯到论文位置的卡片，并明确列出尚缺的复现细节。

## 主要功能

| 功能 | 实际行为 |
| --- | --- |
| 数据与复现规划 | 逐项识别实际使用的数据来源，包括脚注中的辅助数据；整理观测单位、期间、匹配键、筛选、缺失值、变量转换及各模型样本差异，未说明的细节明确标记 |
| 方法解析 | 区分估计量、模型设定、研究设计与识别比较；解释方程、固定效应、标准误、识别假设、实际诊断及剩余问题 |
| 全部正文表覆盖 | 为每张正文表生成 T 卡，包括描述性统计、相关系数和回归表，覆盖各 Panel 及主要列间差异 |
| 中英文对应 | 两套输出共享卡片编号、顺序、数值、方程与出处；中文保留原始变量名及必要的英文术语 |
| 演示文稿与完整文档 | 每张内容幻灯片对应一张卡片；详细字段、推导、诊断和出处放在讲者备注及 Markdown 中 |
| 证据与覆盖检查 | 核对数据来源、方法、变量和正文表是否遗漏，检查单位、显著性、引用及双语一致性 |

卡片按以下顺序组织，数量由论文内容决定：

| 编号前缀 | 卡片内容 |
| --- | --- |
| O | 论文概览：问题、动机、贡献与主要结论 |
| D | 数据来源清单、各数据集及样本构建 |
| V | 因变量、核心解释变量、工具变量及控制变量 |
| H | 论文讨论的理论、假设或隐含预测；没有相应内容时不生成 |
| M | 论文实际实施的方法及其假设、诊断与局限 |
| T | 正文表格及其在论证中的作用 |
| S | 可选总结、证据链及研讨会问题 |

详细字段见 [卡片规范](skills/make-paper-cards/references/card-schema.md) 和 [方法分析指南](skills/make-paper-cards/references/method-analysis.md)。

## 使用条件与功能边界

这是由 Codex 执行的技能包，核心是指令与参考文档。技能目录不包含独立的论文解析、数据下载或幻灯片生成脚本。

- **输入：** 用户提供的 PDF 或 Word 文档，可同时提供相关附录与补充材料。Word 文档能否读取取决于宿主环境的工具。
- **工具条件：** Codex 环境需要能访问输入文件，并具备相应的文档读取、页面检查及演示文稿生成能力。交付可编辑 PPTX 需要可用的演示文稿工具；具体输出位置与格式随用户要求和工具能力确定。工具不可用时须说明限制。
- **覆盖范围：** 默认覆盖所有正文表，不要求单独制作图或附录表卡；相关附录中的变量定义与方法细节仍可作为前面卡片的依据。
- **信息规则：** 论文事实仅来自用户提供的材料。缺失信息写“论文未说明（Not stated in the paper）”，并区分未提供、无法辨读、不适用及原文表述冲突。
- **补充内容：** 分别标注 `[论文证据]`、`[背景知识]` 和 `[我的评估]`。外部资料只能用于明确标注的背景或评估，并单独引用，不能用于补造论文事实。
- **复现范围：** 输出支持规划复现，不代表已经取得原始数据、运行回归或重现结果。

## 安装方法

### 方式一：在当前项目中直接使用

已有本项目文件时，可在 Codex 中明确要求读取技能入口：

```text
请先阅读 skills/make-paper-cards/SKILL.md，并按该技能分析我提供的论文。
```

这种方式直接引用现有文件；无需先复制到技能发现目录。

### 方式二：安装为可发现的本地技能

将**整个** `skills/make-paper-cards/` 文件夹复制到用户级目录 `~/.agents/skills/`，保留 `agents/` 和 `references/`。

Windows PowerShell 示例，须在本项目根目录执行：

```powershell
$paperCardsRoot = Join-Path $HOME ".agents\skills"
$paperCardsTarget = Join-Path $paperCardsRoot "make-paper-cards"

if (Test-Path -LiteralPath $paperCardsTarget) {
    throw "目标技能已存在，请先检查现有版本，避免覆盖。"
}

New-Item -ItemType Directory -Force -Path $paperCardsRoot | Out-Null
Copy-Item -LiteralPath ".\skills\make-paper-cards" -Destination $paperCardsRoot -Recurse
```

如果只希望在某个项目中使用，也可以把完整文件夹放到该项目的 `.agents/skills/make-paper-cards/`。选择一种安装位置即可，避免出现同名副本。

目录与发现规则依据 [Codex 官方技能文档](https://learn.chatgpt.com/docs/build-skills)。安装后在技能选择器中确认 `make-paper-cards`；如果没有显示，重启 Codex 后重试。CLI 或 IDE 扩展可通过 `$make-paper-cards` 显式调用。

## 使用方法

1. 提供论文文件或 Codex 可访问的文件路径；相关附录、变量定义及补充材料可一并提供。
2. 选择或明确调用 `make-paper-cards`，说明教学用途和输出目录。
3. 检查生成的两套演示文稿及 Markdown。幻灯片显示核心内容，完整技术细节见讲者备注和 Markdown。
4. 根据标出的信息缺口、表述冲突与覆盖检查提出修改意见。多篇论文可按“第一篇验证、反馈修订、第二篇再验证”的顺序处理。

## 输入示例

以下 `paper.pdf` 为示例文件名，使用时替换为实际附件或路径：

```text
请使用 $make-paper-cards 分析附件 paper.pdf。
我正在准备实证公司金融方法的入门博士研讨课。

请分别生成中文和英文两套卡片：
- 数据细节达到规划复现的程度，逐项说明实际使用的数据集、合并与样本构建。
- 解释每种方法的直觉、方程、假设和论文实际报告的检验。
- 覆盖全部正文表；不单独制作图或附录表卡，但可引用附录变量定义。
- 一张内容幻灯片对应一张卡片，详细内容保留在讲者备注和 Markdown。
- 清楚区分论文证据、背景知识和你的评估。

请将结果保存到 output/paper/。
```

Word 输入时，可替换为 `paper.docx`，由具备 Word 读取能力的环境处理。

## 输出示例

文件名为示意，实际命名、卡片数量和交付位置按任务确定：

```text
output/paper/
├── paper.zh.pptx    # 中文卡片，含完整讲者备注
├── paper.en.pptx    # 英文卡片，与中文版本编号和证据对应
├── paper.zh.md      # 完整中文卡片、目录及覆盖检查
└── paper.en.md      # 完整英文卡片、目录及覆盖检查
```

Markdown 内容示例，节选自首轮验证的辅助数据卡：

```markdown
### [D2] 数据：行业女性就业工具变量

- [论文证据] 数据来源为《中国劳动统计年鉴》，研究期为1999-2011年。
- 用途：%_WomenWorkers 在表3-4中作为 %_Women 的工具变量。
- 具体年鉴版本、行业代码对照和匹配规则：
  论文未说明（Not stated in the paper）。
- 出处：第4.2节及脚注10，印刷页176，PDF第8页。
```

完整输出还会包含数据集卡、变量表、方法假设与诊断、各正文表的结果解释，以及“正文表 → T 卡”“方法 → M 卡”“数据来源 → D 卡”的覆盖对应关系。经济幅度如需另行计算，须列出输入数值、公式和单位。

## 项目结构

```text
README.md
.gitignore
skills/
└── make-paper-cards/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        ├── card-schema.md
        ├── method-analysis.md
        ├── delivery.md
        └── quality-checks.md
```

[SKILL.md](skills/make-paper-cards/SKILL.md) 是技能入口；[openai.yaml](skills/make-paper-cards/agents/openai.yaml) 提供显示名称、简短说明与默认提示词。输出规范和检查要求分别见 [交付说明](skills/make-paper-cards/references/delivery.md) 与 [质量检查](skills/make-paper-cards/references/quality-checks.md)。

## 验证状态

### 2014 年论文：已完成首轮验证

使用 *Do women directors improve firm performance in China?* 完成一次真实 PDF 输入验证：

- 每种语言生成28张卡片，覆盖全部9张正文表。
- 每套演示文稿31页，包含封面、导航、28张卡片和覆盖检查。
- 已检查保存后的演示文稿渲染、文件结构、讲者备注完整性及 Markdown 链接。
- 技能通过官方 `quick_validate.py` 结构验证；该检查不等于实证内容正确性认证。

本地结果位于 `validation/2014/`，文件包括 `2014-women-directors.zh.review.pptx`、`2014-women-directors.en.review.pptx`、两份对应 Markdown 及 `validation-report.md`。仍有原文信息缺口和解释待核实事项，已在审阅稿中标出。演示文稿通过工具渲染检查，尚未在 Microsoft PowerPoint 应用中打开验证。

### 2021 年论文：尚未验证

保留为第二轮材料，等待首轮反馈与技能修订后再测试。Word 输入流程也尚未进行真实文档验证。

`validation/`、`.build/` 等本地产物已由 `.gitignore` 排除，不属于分发技能必需文件。原始论文、全文提取、页面图像及个人路径不应打包进技能；新取得的项目副本未必包含这些本地验证结果。

