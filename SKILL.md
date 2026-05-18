---
name: resume-tailor-skill
description: "Use this skill when a user wants to tailor their resume to a specific job description (JD). Triggers include: uploading a resume + JD, asking to optimize resume for a role, wanting to improve resume match rate, or preparing for interviews."
---

# Resume Tailor Skill
# 简历定向优化技能

## What this skill does | 这个skill做什么
针对特定岗位JD，系统性分析并改写简历，最大化简历与岗位的匹配度，同时生成面试追问答案手册。

## Step-by-step process | 执行步骤

### Step 1: Analyze the JD | 第一步：分析岗位JD
- 判断岗位能力定位（执行/协调/决策/管理）
- 提炼5-10个关键词，分三类：硬技能、相关经验、软能力
- 识别用人团队的核心痛点
- 通过JD文风判断公司文化

### Step 2: Audit the resume | 第二步：诊断现有简历
- 对照JD关键词，标记高匹配/低匹配/无关经历
- 识别硬技能空白和经历缺口
- 提出删减建议（与JD完全无关的内容大胆删）

### Step 3: Rewrite experience entries | 第三步：改写经历
- 用STAR法则重写：背景→任务→行动→结果
- 每条bullet用四字标签开头（如：需求洞察：/品牌谈判：）
- 尽量量化结果（数字、比例、规模）
- 自然融入JD关键词，不生硬堆砌
- 短期经历（不足一个月）合并处理，不单独列条

### Step 4: Fill skill gaps | 第四步：填补能力空白
- 针对硬技能缺口，建议1-2个可在一周内完成的自主项目
- 项目必须产出真实可展示的成果（SOP/分析报告/工具文档）
- 项目描述必须能在面试中被追问和验证

### Step 5: Generate interview Q&A | 第五步：生成面试追问答案
- 针对每条经历预设3个HR最可能追问的问题
- 答案基于真实细节，诚实可信
- 标注哪些简历描述需要在面试前用真实经历验证

## Output format | 输出格式
1. JD四维分析报告（能力定位/关键词/痛点/文化）
2. 改写后的简历内容（含四字标签）
3. 面试追问答案手册
4. 能力空白填补建议

## Key principles | 核心原则
- 不捏造经历，只用JD语言重新包装真实经历
- 简历是敲门砖，细节留给面试
- 数字和量化数据必须与用户确认后再写入
- 自主项目有真实产出才有说服力
- HR看的是结果和证据，不是自我评价

## Example | 使用示例
用户上传简历和JD后，按以下顺序执行：
1. 先输出JD分析报告，确认岗位理解
2. 诊断简历匹配度，列出问题清单
3. 逐条改写经历，用户确认细节
4. 生成面试追问答案手册
5. 补充自主项目建议（如有能力空白）