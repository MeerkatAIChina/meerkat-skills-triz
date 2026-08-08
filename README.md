# meerkat-skills-triz

Meerkat 的 TRIZ 创新方法论 Skill Pack，供 qm 内核通过 skill pack 机制导入。

## 内容

| 目录 | 说明 |
|------|------|
| `skills/triz-verification` | 创新想法验证主流程（编排入口） |
| `skills/triz-technical-contradiction` | 技术矛盾 + 39 工程参数 + 矛盾矩阵 |
| `skills/triz-physical-contradiction` | 物理矛盾 + 四种分离原理 |
| `skills/triz-40-principles` | 40 发明原理知识库（references/ 按需读取） |
| `skills/triz-functional-analysis` | 功能分析 |
| `skills/triz-evolution-laws` | 八大技术系统进化法则 |
| `skills/triz-ariz-algorithm` | ARIZ-85C 九步骤算法 |
| `skills/triz-certification-system` | TRIZ 四级认证体系 |
| `workflows/`、`templates/` | 验证流程定义与报告模板（共享资产） |

## 约定

- 每个技能 = `skills/<name>/SKILL.md` + 同目录附件；frontmatter 只需 `name` + `description`。
- 仓库不含 qm 专属配置；`syncMode` / `trustTier` / `targetScopeId` / `subset` 在注册时由 qm admin API 指定。
