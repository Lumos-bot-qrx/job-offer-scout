# Job Offer Scout — 求职背调与简历优化助手

> CodeBuddy Skill：当用户提供目标公司岗位 JD 和个人简历时，自动完成公司背调、社交媒体舆情收集、JD-简历匹配度分析与修改建议、Boss直聘打招呼话术生成，最终输出一份结构化 Markdown 报告。

## 功能概览

| 阶段 | 任务 | 数据来源 |
|------|------|----------|
| 阶段1 公司背景调查 | 工商信息、融资历程、权威媒体报道、岗位业务线分析、是否值得去的综合判断 | 企查查、央视网、人民网、新华网 |
| 阶段2 社交媒体舆情 | 员工评价、避雷帖、吐槽内容，帖子+评论区精华整理 | 小红书、抖音、快手、脉脉、知乎 |
| 阶段3 JD-简历匹配分析 | 拆解JD、逐项匹配、计算匹配度百分比、给出可落地的简历修改建议 | 用户提供 |
| 阶段4 Boss直聘话术 | 生成2-3个版本的打招呼文案（精简/标准/诚意版） | 基于JD+简历 |

## 文件结构

```
job-offer-scout/
├── SKILL.md                                    # 主技能文件（触发规则 + 四阶段工作流）
└── references/
    ├── company_evaluation_framework.md          # 公司五维评估模型
    └── jd_resume_matching_guide.md              # JD-简历匹配度分析方法论
```

## 安装方式

将本仓库下载或克隆后，解压到 `.codebuddy/skills/` 目录即可：

```bash
git clone https://github.com/Lumos-bot-qrx/job-offer-scout.git
cp -r job-offer-scout ~/.codebuddy/skills/
```

安装后，当你在 CodeBuddy 中提供岗位 JD 和简历时，该 Skill 会自动触发。
