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

## qm Skills 工作与加载机制

本仓库通过 qm 的 skill pack 机制加载，完整链路如下：

```
本仓库（git，内容源头）
   │  qm 启动脚本读取部署方的 skillpacks.conf 清单，逐个调用 admin API
   ▼
注册：POST /v1/admin/skill-packs（登记 url + ref + trustTier + subset）
   │
   ▼
导入：POST /v1/admin/skill-packs/<id>/import
   │  core 现场 git clone 本仓库到临时目录 → 解析 pack.yaml → 校验并拷贝 skills
   │  → 存入 core 存储（org 作用域）→ 删除临时文件
   ▼
运行：agent 对话命中触发场景时按需加载对应技能
```

要点：

- **注册单位 = git 仓库**。qm 只认 git 地址（url + ref），零散文件无法注册。
- **导入是一次性拷贝**。core 读完内容后即与仓库脱离，不会持续跟踪；仓库更新后需重新导入（部署方重跑启动脚本即可，core 每次导入都会拉取最新内容）。
- **导入参数在注册时指定**（`trustTier=internal`、`subset=all` 等），仓库本身不含任何 qm 部署配置，保持环境无关。
- core 使用内存存储的部署中，重启后需重新注册导入（启动脚本幂等，重跑即恢复）。

## Skill Pack 标准

qm 识别的标准 pack 结构：

```
<repo-root>/
├── pack.yaml                ← 包清单：id、name、version、description、triggers（触发词）、
│                              entry（入口 workflow/template）、skills_dir
├── skills/                  ← 技能库，每个子目录是一个技能
│   └── <skill-name>/
│       ├── SKILL.md         ← 必需：frontmatter（name + description）+ 方法论正文
│       └── references/      ← 可选：按需加载的附件（不要预加载，正文里注明 read 时机）
├── workflows/               ← 编排流程定义（*.workflow.yaml + steps/ 步骤文件）
└── templates/               ← 产出物模板（报告格式等共享资产）
```

校验规则（不满足会在导入时被记为 malformed 并跳过）：

- `SKILL.md` 必须以 `---` frontmatter 开头且闭合；
- frontmatter 至少包含 `name` 与 `description`；
- `name` 为 1–128 位 ASCII 字母/数字/点/下划线/连字符，以字母或数字开头，不以点结尾；
- 技能名在目标作用域内不得与已有技能冲突（collision）。

当前状态可用 qm admin API 验证：`GET /v1/admin/skill-packs` 应显示本仓库 `lastImport.status=ok` 且 `imported=8`。
