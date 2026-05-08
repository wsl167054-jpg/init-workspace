# init-workspace

OpenClaw 工作区初始化向导 Skill。

当用户首次安装 OpenClaw 并说"帮我初始化"时，这个 Skill 会启动一个结构化的采访流程，逐问填写 `USER.md` 和 `SOUL.md`，把占位模板变成真实的用户画像和 AI 人格配置。

## 核心特点

- **一次一个问题**：不一次性抛多个问题，用户答完一个再问下一个
- **不猜测不推理**：答案模糊就追问澄清，绝不脑补填充
- **填满占位符即可**：不扩展额外内容，只替换模板已有字段
- **全部中文输出**：最终文档完全中文，不含英文句子
- **审查后才定版**：填完后自动审查脑补/遗漏/矛盾，用户确认后才定版

## 安装

通过 SkillHub：

```bash
skillhub install init-workspace
```

或直接克隆到 OpenClaw workspace：

```bash
cd ~/.openclaw/workspace/skills/
git clone https://github.com/你的用户名/init-workspace.git
```

## 触发方式

对 OpenClaw 说以下任意表达即可触发：

- "帮我初始化"
- "初始化一下"
- "初始化 OpenClaw"
- "配置我的 workspace"
- "initialize"
- "setup my workspace"

## 采访流程

1. **Phase 1：USER.md** — 逐个字段采访，填写用户基本信息、背景、近期关注
2. **Phase 2：SOUL.md** — 逐个字段采访，填写 AI 助手的人格、说话风格、边界
3. **Phase 3：审查** — 检查脑补内容、未填占位符、矛盾、模糊表述
4. **Phase 4：定版** — 贴出完整文档，用户确认或修改后定版

## 文件结构

```
init-workspace/
├── SKILL.md                          # 核心指令：触发条件 + 完整流程
└── references/
    ├── question-strategy.md          # 清晰度判断标准 + 追问话术模板
    └── audit-checklist.md            # 六步审查清单
```

## 使用示例

```
用户：帮我初始化
AI：好的，我们先从 USER.md 开始。第一个问题：你叫什么名字？
用户：我叫王世龙，你可以喊我龙哥
AI：（记录到 USER.md）好的。下一个问题：你的代词偏好是什么？
...
```

## 规则约束（不可协商）

1. 每次只问一个问题
2. 不猜测不推理，模糊就追问
3. 填满占位符即可，不扩展
4. 不贴原话，自己提炼到能理解为止
5. 边问边写，不批量攒到最后
6. **所有内容必须使用中文**

## License

MIT

## 作者

王世龙（龙哥）— 营销咨询创业者，帮中小企业老板用 AI 降本增效
