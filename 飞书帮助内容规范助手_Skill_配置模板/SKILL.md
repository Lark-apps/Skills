---
name: 飞书帮助内容规范助手_Skill_配置模板
description: 当在飞书/Lark帮助中心进行内容创作，并需要获取规范指导或执行内容合规性检查时。
---

<!-- BLOCK_1 | doxcntRSMI8XEHByIraUT5hrfdf -->
## 1. Skill 概述<!-- END_BLOCK_1 -->

<!-- BLOCK_2 | doxcneSyji5w6FztMrUJMB4EAid -->
<table header-row="true" col-widths="120,600">
    <tr>
        <td>**配置项**</td>
        <td>**说明**</td>
    </tr>
    <tr>
        <td>**技能名称**</td>
        <td>飞书帮助内容规范助手</td>
    </tr>
    <tr>
        <td>**技能标识**</td>
        <td>`feishu-help-style-guard`</td>
    </tr>
    <tr>
        <td>**技能定位**</td>
        <td>面向飞书/Lark 帮助中心内容创作者，提供“规范问答、内容合规检查”两类核心能力的一体化助手，旨在提升帮助内容的规范性与产出效率。</td>
    </tr>
    <tr>
        <td>**目标受众**</td>
        <td>- **核心用户**：飞书/Lark 帮助中心的内容创作者、编辑、质检人员。
- **次级用户**：偶尔需要撰写帮助文档的产品经理、运营等角色。</td>
    </tr>
    <tr>
        <td>**入口形态**</td>
        <td>- **主要**：Chat 形态的 Skill，支持在 Aime 对话、飞书机器人对话等场景下调用。
- **扩展**：可将能力封装为服务，嵌入运营自建的 Web 页面中。</td>
    </tr>
</table>
<!-- END_BLOCK_2 -->

<!-- BLOCK_3 | doxcn2bnwN4qyVwGV1gzgZm2Aoe -->
## 2. 能力矩阵与意图设计<!-- END_BLOCK_3 -->

<!-- BLOCK_4 | doxcnXsr0cxk7uwXlTmKTlQyCGh -->
Skill 的核心能力围绕两个意图展开，系统需能自动识别用户意图，同时也支持用户通过界面按钮显式触发。
<!-- END_BLOCK_4 -->

<!-- BLOCK_5 | doxcnxP97L2m9hNLl3GVISwpFPf -->
<table header-row="true" col-widths="150,250,320">
    <tr>
        <td>**意图标识**</td>
        <td>**意图描述**</td>
        <td>**典型触发场景（示例）**</td>
    </tr>
    <tr>
        <td>`ASK_GUIDELINE`</td>
        <td>**规范问答**：当用户对写作规范有疑问时，基于知识库进行智能问答。</td>
        <td>- “Task 文章的标题应该怎么写？”
- “截图规范里对高亮有什么要求？”
- “数字和单位之间要不要加空格？”</td>
    </tr>
    <tr>
        <td>`CHECK_CONTENT`</td>
        <td>**内容合规检查**：用户输入待检查的文本，Skill 依据规范进行自动化检查，并返回问题列表与修改建议。</td>
        <td>- 用户直接粘贴一篇完整的帮助文档草稿。
- “帮我看看这段文字有没有不符合规范的地方。”
- 用户上传一篇云文档链接或文档截图（扩展能力）。</td>
    </tr>
</table>
<!-- END_BLOCK_5 -->

<!-- BLOCK_6 | doxcnpsDSTy1GnB4zq03tlfOVOc -->
## 3. 输入与输出规范<!-- END_BLOCK_6 -->

<!-- BLOCK_7 | doxcnaScdBoJMiUcw3PGH2wHPjf -->
### 3.1. 意图：`ASK_GUIDELINE` (规范问答)<!-- END_BLOCK_7 -->

<!-- BLOCK_8 | doxcnKKRguiswslb9zHU2yWxaGe -->
<table header-row="true" col-widths="120,250,350">
    <tr>
        <td>**类型**</td>
        <td>**字段/结构**</td>
        <td>**说明与示例**</td>
    </tr>
    <tr>
        <td>**输入**</td>
        <td>`query: string`</td>
        <td>用户的自然语言提问。
**示例**：“FAQ 问答的标题应该怎么写才规范？”</td>
    </tr>
    <tr>
        <td rowspan="3">**输出**</td>
        <td>`conclusion: string`</td>
        <td>**核心结论**：对用户问题的直接、总结性回答。
**示例**：“FAQ 问答的标题应采用问句形式，并以问号结尾。如果是问题合集，可以使用‘产品/功能名称 + 常见问题’的格式。”</td>
    </tr>
    <tr>
        <td>`rules: array`</td>
        <td>**相关规范列表**：一个包含具体规范条款的数组。
```json
[  
  {  
    "severity": "强制",  
    "source_doc": "内容原则性规范",  
    "source_chapter": "文章结构样式 > 标题",  
    "content": "标题是疑问语气的，句末加问号，但不可连用问号。"  
  },  
  {  
    "severity": "建议",  
    "source_doc": "内容原则性规范",  
    "source_chapter": "文章结构样式 > 标题",  
    "content": "不建议在标题中使用问号以外的标点符号，慎用‘、’‘/’。"  
  }  
]
```</td>
    </tr>
    <tr>
        <td>`reference: object`</td>
        <td>**引用来源**：指向规范文档的具体章节链接（如有）。</td>
    </tr>
</table>
<!-- END_BLOCK_8 -->

<!-- BLOCK_9 | doxcnmIXrQnsq2zJvyUma7vqHhe -->
### 3.2. 意图：`CHECK_CONTENT` (内容合规检查)<!-- END_BLOCK_9 -->

<!-- BLOCK_10 | doxcnIKVlQuQwQd1iSFvTq0rCrg -->
<table header-row="true" col-widths="120,250,350">
    <tr>
        <td>**类型**</td>
        <td>**字段/结构**</td>
        <td>**说明与示例**</td>
    </tr>
    <tr>
        <td rowspan="2">**输入**</td>
        <td>`content: string`</td>
        <td>**待检查文本**：用户粘贴的完整文章内容。（首版核心）</td>
    </tr>
    <tr>
        <td>`metadata: object`</td>
        <td>**元数据（可选）**：用于更精准地应用规范。
**示例**：
`{ "doc_type": "Task", "language": "CN" }`
后续可扩展为云文档链接或图片 OCR 结果。
`{ "lark_doc_url": "https://..." }`</td>
    </tr>
    <tr>
        <td rowspan="2">**输出**</td>
        <td>`summary: object`</td>
        <td>**检查总览**：
- `score: string` (例如：优秀 / 合规 / 待优化)
- `issues_count: object` (例如：`{ "mandatory": 2, "recommended": 5 }`)
- `main_issues: array` (例如：`["标题", "用词"]`)</td>
    </tr>
    <tr>
        <td>`issues: array`</td>
        <td>**问题列表**：包含所有检查出的问题详情。
```json
[  
  {  
    "id": "issue-001",  
    "severity": "强制",  
    "category": "用词与标点",  
    "description": "版本号 'V6.0 版本' 写法不规范，不应将 'V' 与 '版本' 同时使用。",  
    "quote": "...请将飞书桌面端升级至 V6.0 版本及以上...",  
    "location": "第 3 段，第 2 句",  
    "suggestion": "应修改为 'V6.0 及以上版本'。",  
    "rule_reference": {  
      "source_doc": "内容原则性规范",  
      "source_chapter": "词汇 > 版本号写法"  
    }  
  },  
  {  
    "id": "issue-002",  
    "severity": "建议",  
    "category": "标题",  
    "description": "同级标题 '创建日历' 和 '对已创建的日历进行编辑' 结构不一致。",  
    "quote": "## 创建日历 ... ## 对已创建的日历进行编辑",  
    "location": "H2 标题",  
    "suggestion": "建议统一为动宾结构，例如 '编辑日历'。",  
    "rule_reference": {  
      "source_doc": "内容原则性规范",  
      "source_chapter": "文章结构样式 > 标题"  
    }  
  }  
]
```</td>
    </tr>
</table>
<!-- END_BLOCK_10 -->

<!-- BLOCK_11 | doxcnQtQYuh2L8kVwsJWhR7fZAb -->
## 4. 知识库与检索策略<!-- END_BLOCK_11 -->

<!-- BLOCK_12 | doxcnvjurnvRapZfc0O4VjIFXCe -->
为支撑 Skill 的各项能力，需将[内容原则性规范](ref_0_内容原则性规范.md)与[用户及 AI 友好写作规范](ref_1_用户及 AI 友好写作规范.md)两份文档进行结构化处理，构建成知识库。
<!-- END_BLOCK_12 -->

<!-- BLOCK_13 | doxcnTim60meKAEQnbOrtSVlwOe -->
<table header-row="true" col-widths="150,570">
    <tr>
        <td>**策略维度**</td>
        <td>**实施细则**</td>
    </tr>
    <tr>
        <td>**知识单元切分**</td>
        <td>- **切分粒度**：以文档中的 **H3 标题** 或 **表格中的每一行** 作为一个独立的知识单元（Chunk）。每个单元都应是原子化、高内聚的。
- **内容保留**：保留原始的文本描述、示例（Good/Avoid）和截图说明。</td>
    </tr>
    <tr>
        <td>**元数据（Metadata）**</td>
        <td>为每个知识单元添加丰富的元数据字段，这是实现精准检索和逻辑判断的关键。
```yaml
- chunk_id: "rule_title_001"  
  content: "操作引导类文章标题，须使用动宾结构..."  
  source_doc: "内容原则性规范"  
  source_chapter: "文章结构样式 > 标题"  
  doc_type: ["Task"] # 适用的文章类型  
  language: ["CN", "EN", "JP"] # 适用的语言  
  severity: "强制" # 规范层级
```</td>
    </tr>
    <tr>
        <td>**“强制/建议”标记**</td>
        <td>- **数据落库**：在元数据中设立 `severity` 字段，其值严格限定为 **强制** 或 **建议**。
	- **强制** 对应“原则性规范”。
	- **建议** 对应“卓越化规范”或非强制性建议。
- **判断依据**：直接从《内容原则性规范》的表格中提取“强制/建议”列的值。对于《用户及 AI 友好写作规范》，大部分可标记为 `建议`，除非明确引用了原则性规范。</td>
    </tr>
    <tr>
        <td>**检索策略**</td>
        <td>- **规范问答 (ASK_GUIDELINE)**：采用混合检索。
	- **语义检索**：基于用户 Query 的意图，在知识库中进行向量检索，召回 Top-K（例如 K=5）最相关的知识单元。
	- **关键词过滤**：结合元数据进行精确过滤，例如当用户问及“Task 文章”时，通过 `doc_type: "Task"` 过滤结果。
- **合规检查 (CHECK_CONTENT)**：采用规则与模型结合。
	- **规则引擎**：对于确定性高的规范（如“标题不超过20个字”、“V6.0 版本”错误写法），直接通过正则表达式或硬编码规则进行巡检，速度快、准确率高。
	- **模型判断**：对于需要上下文理解的规范（如“标题结构是否一致”、“段落主题是否单一”），将待查内容与相关知识单元一同输入给大语言模型进行判断。</td>
    </tr>
</table>
<!-- END_BLOCK_13 -->

<!-- BLOCK_14 | doxcnSx9ltD5L0q8b7U9RmEp9je -->
## 5. 交互与体验规范<!-- END_BLOCK_14 -->

<!-- BLOCK_15 | doxcnKDqrGqGYr8eoDDMJbHFdcc -->
<table header-row="true" col-widths="150,570">
    <tr>
        <td>**规范维度**</td>
        <td>**要求与说明**</td>
    </tr>
    <tr>
        <td>**默认语言**</td>
        <td>- Skill 的所有返回内容，包括提示、错误信息、检查结果等，**默认使用中文**。
- 仅当用户在输入 `metadata` 中明确指定 `language` 为 `EN` 或 `JP` 时，才切换至对应语言输出。</td>
    </tr>
    <tr>
        <td>**回答风格**</td>
        <td>- **客观专业**：语气保持客观、冷静、专业，避免使用过度口语化、情绪化的词汇。
- **用户视角**：统一使用第二人称“你”，而非“您”。
- **清晰直接**：回答问题时，先给出直接结论，再提供详细解释和规范原文，遵循“总-分”结构。</td>
    </tr>
    <tr>
        <td>**严重程度标签**</td>
        <td>- 在 `CHECK_CONTENT` 的输出中，必须清晰地标记每个问题的严重程度。
	- **强制（原则性规范）**：建议使用醒目的视觉元素，如红色标签 `<font color="red">【强制】</font>`，表示必须修复。
	- **建议（卓越化规范）**：使用相对温和的视觉元素，如橙色或蓝色标签 `<font color="orange">【建议】</font>`，表示推荐优化。</td>
    </tr>
    <tr>
        <td>**示例输出卡片**</td>
        <td>- 在 Chat 场景中，应将 `CHECK_CONTENT` 的结果格式化为易于阅读的卡片。
- **卡片结构**：
	- **顶部**：总体结论（如“发现 2 个强制问题，5 个建议问题”）。
	- **中部**：可折叠/分页的问题列表，每个问题项包含问题描述、违规引文和修改建议。
	- **底部**：提供“查看完整规范”或“再次检查”的快捷操作按钮。</td>
    </tr>
</table>
<!-- END_BLOCK_15 -->

<!-- BLOCK_16 | doxcnoASEljOXC2OKiRW1veDtBh -->
## 6. 前端视觉规范速查（若需独立页面）<!-- END_BLOCK_16 -->

<!-- BLOCK_17 | doxcn5P2rmReyL9Gz2O2OAokzNc -->
<callout icon="bulb" bgc="5" bc="5">
此部分为给前端开发的快速参考，若 Skill 以独立的 Web 页面或嵌入式应用形态存在。
</callout>
<!-- END_BLOCK_17 -->

<!-- BLOCK_18 | doxcnjWkzhpqKYJqpP0SIK0HyGb -->
<table header-row="true" col-widths="150,570">
    <tr>
        <td>**视觉元素**</td>
        <td>**规范值**</td>
    </tr>
    <tr>
        <td>**布局**</td>
        <td>- **桌面端**：推荐采用 **两栏布局**（左侧输入/操作区，右侧结果展示区）。
- **移动端**：响应式切换为 **单栏布局**，操作区和结果区上下排列。</td>
    </tr>
    <tr>
        <td>**配色**</td>
        <td>- **主色 (Primary)**: `#2563EB` (飞书蓝，用于按钮、链接、高亮边框)
- **错误/强制 (Error/Mandatory)**: `#EF4444` (用于强制问题的提示、高亮、下划线)
- **成功/合规 (Success/Compliant)**: `#10B981` (用于合规通过的提示)
- **背景 (Background)**: `#F8FAFC`
- **正文 (Text)**: `#1E293B`</td>
    </tr>
    <tr>
        <td>**圆角 (Border Radius)**</td>
        <td>`8px` (用于卡片、按钮、输入框等大多数组件)</td>
    </tr>
    <tr>
        <td>**间距 (Spacing)**</td>
        <td>`16px` (作为基础间距单位，用于模块、卡片之间的外边距)</td>
    </tr>
    <tr>
        <td>**响应式设计**</td>
        <td>需确保在不同尺寸的桌面和移动设备上均有良好的可读性和操作体验。</td>
    </tr>
</table>
<!-- END_BLOCK_18 -->

<!-- BLOCK_19 | doxcnuL0mOuNS3vEjMsJtNOj7gd -->
## 7. 接口与配置示例<!-- END_BLOCK_19 -->

<!-- BLOCK_20 | doxcnnWgD8BiVR3b0fPW4G0Yhzd -->
以下为一个简化的 YAML 配置示例，用于定义 Skill 的意图识别规则和部分固定返回内容。
<!-- END_BLOCK_20 -->

<!-- BLOCK_21 | doxcn67MDnU7kckrEiqICPx3qNh -->
```yaml
skill_name: feishu-help-style-guard
version: 1.0.0
intents:
  - name: ASK_GUIDELINE
    triggers:
      - type: keywords
        value: ["怎么写", "规范是", "可不可以", "对不对", "标题", "FAQ", "版本号", "截图"]
  - name: CHECK_CONTENT
    triggers:
      - type: keywords
        value: ["检查", "看看", "合规", "质检"]
      - type: condition
        value: "len(user_input.content) > 200"
knowledge_base:
  path: "./knowledge_base_chunks.json"
  embedding_model: "bge-large-zh-v1.5"
output_templates:
  check_content_card:
    title: "内容合规检查报告"
    elements:
      - type: div
        fields:
          - text: "**总体结论**: {{summary.score}}"
          - text: "**强制问题**: {{summary.issues_count.mandatory}} 个"
          - text: "**建议问题**: {{summary.issues_count.recommended}} 个"
      - type: hr
      - type: loop
        source: "{{issues}}"
        template:
          - type: div
            text: "<font color='{{item.severity == \"强制\" ? \"red\" : \"orange\"}}'>【{{item.severity}}】</font> **{{item.category}}**: {{item.description}}"
            extra:
              type: button
              text: "查看详情"
              action: "show_issue_details"
              value: "{{item.id}}"
```
<!-- END_BLOCK_21 -->

<!-- BLOCK_22 | doxcn33N7BjVJJHCwpX5smKgfuc -->
## 8. 测试用例<!-- END_BLOCK_22 -->

<!-- BLOCK_23 | doxcnsWlD5IAO1ayoia8CvcdwFg -->
<table header-row="true" col-widths="100,200,220,200">
    <tr>
        <td>**意图**</td>
        <td>**用户输入**</td>
        <td>**预期核心输出**</td>
        <td>**验证点**</td>
    </tr>
    <tr>
        <td>`ASK_GUIDELINE`</td>
        <td>“Task 文章的标题有什么强制要求吗？”</td>
        <td>返回关于“动宾结构”、“字数限制”、“管理员”露出等强制性规范。</td>
        <td>- 能正确识别意图。
- 返回结果包含 `severity: "强制"` 的条款。</td>
    </tr>
    <tr>
        <td rowspan="2">`CHECK_CONTENT`</td>
        <td>`内容`: “...请升级到飞书 V5.2 版本...”</td>
        <td>检测出“版本号写法不规范”的强制问题，并给出“V5.2 及以上版本”的修改建议。</td>
        <td>- 能识别确定性规则错误。
- 问题严重程度为 `强制`。</td>
    </tr>
    <tr>
        <td>`内容`: “## 添加任务描述 \n ... \n ## 对已添加的任务评论进行管理”</td>
        <td>检测出“同级标题结构不一致”的建议问题。</td>
        <td>- 能识别需要上下文理解的格式问题。
- 问题严重程度为 `建议`。</td>
    </tr>
</table>
<!-- END_BLOCK_23 -->



## Referenced Documents

The following referenced documents are available for detailed content:
- `ref_0_内容原则性规范.md`: 内容原则性规范
- `ref_1_用户及 AI 友好写作规范.md`: 用户及 AI 友好写作规范
