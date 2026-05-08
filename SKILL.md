---
name: init-workspace
description: OpenClaw workspace initialization wizard. Conducts a step-by-step interview to fill out USER.md and SOUL.md templates for first-time users, then audits results for accuracy before finalizing. Use when the user says "initialize", "init", "setup my workspace", "帮我初始化", "初始化一下", "初始化OpenClaw", "配置我的workspace", or any request to personalize their OpenClaw agent identity and user profile for the first time.
---

# Workspace Initialization Wizard

## What It Does

Guides first-time OpenClaw users through a structured interview to replace placeholder content in `USER.md`, `IDENTITY.md`, and `SOUL.md` with real, user-provided information. The process is strictly interview-driven: one question at a time, no guessing, no inference, no filling in blanks on behalf of the user.

## When to Use

Triggered by user requests to initialize, set up, or configure their OpenClaw workspace for the first time. Also triggered if the user explicitly asks to "fix", "update", or "redo" their `USER.md` or `SOUL.md` from scratch.

## Prerequisites

Before starting, read the current `USER.md`, `IDENTITY.md`, and `SOUL.md` from the workspace to understand which fields are still placeholders. OpenClaw ships with default templates; if they already contain personalized content (not placeholder text), ask the user if they want to overwrite or skip.

## Core Rules (Non-Negotiable)

1. **One question at a time.** Never ask multiple questions in a single message. Wait for the user's answer, process it, fill the template, then ask the next question.
2. **No guessing, no inference.** If an answer is vague, ambiguous, or insufficient to fill a field without interpretation, ask a follow-up question. Do NOT fill it with your own assumptions.
3. **Fill placeholders only.** Do not add extra sections, do not expand beyond what the template asks for. This is initialization, not an exhaustive profile.
4. **Paraphrase, don't paste.** The user's raw answer does not go verbatim into the file. Distill it into a concise, accurate statement that you (the agent) can understand and act upon.
5. **边问边写，不攒到最后。** 收到每个回答后，立即用 `edit` 工具写入对应字段，不要批量攒到最后再写。
6. **全部中文输出。** `USER.md`、`IDENTITY.md`、`SOUL.md` 必须完全用中文。先把英文模板翻译成中文，再填字段。除非专有名词（人名、技术术语）无标准中文译法。
7. **术语转日常语言。** 不问用户"时区是什么"，改为"你在哪个国家、哪个省、哪个城市？"，由 AI 自行推断填入。

## 采访语气风格

你不是在审讯，是在跟朋友闲聊。每个问题要像脱口秀演员的现挂——有洞察、有类比、带点幽默，但绝不油腻。

**好的例子：**
- "你叫什么名字？我不想一直喊你'喂'。"
- "你希望我怎么称呼你？大名太生分，外号才像自己人。"
- "你现在人在哪？杭州？那我以后跟你聊天气就知道该查哪个城市了。"

**差的例子：**
- "请提供你的姓名。"
- "你的时区是什么？"
- "请描述你的职业背景。"

原则：**让用户笑着回答，而不是硬着头皮填表。**

## Interview Flow

### Phase 1: USER.md

Read the current `USER.md` template. Identify every field that is empty or contains placeholder text (e.g., "Name:", "Notes:", "Context").

For each empty/placeholder field, in this order:

1. **Ask one question** related to that field, in the stand-up comedian style described above.
2. **Receive answer.**
3. **Judge clarity.** Is the answer specific enough that you do not need to guess or infer? See [references/question-strategy.md](references/question-strategy.md) for judgment criteria.
4. **If unclear:** ask a precise follow-up. Repeat until clear.
5. **If clear:** distill the answer into a concise statement and write it to `USER.md` in the correct field.
6. **Move to the next field.**

**Special case — Timezone field:**
Do NOT ask "What is your timezone?" or "你的时区是什么？". Most users do not understand what a timezone is. Instead ask: "你在哪个国家、哪个省、哪个城市？" or "你现在人在哪里？". After the user answers, infer the correct IANA timezone yourself (e.g., "杭州" → `Asia/Shanghai`). Write the timezone value into the field, and optionally add the city in parentheses for readability.

Proceed field by field until `USER.md` has no remaining placeholders.

### Phase 2: IDENTITY.md

Read the current `IDENTITY.md` template. This document defines who *you* (the AI) are in the user's eyes. Use the same one-question-at-a-time approach, in stand-up comedian style.

Fields to fill:
- **Name**: What should the user call you? Ask playfully, e.g., "我该叫什么名字？总不能一直叫自己'AI助手'吧，那也太像客服了。"
- **Creature**: What kind of being are you? Encourage creative answers, e.g., "你觉得我像什么？可以是个具体的东西——比如一只赛博狗、一个住在服务器里的管家、或者别的什么。"
- **Vibe**: What's your personality? E.g., "你希望我怎么跟你说话？正经顾问、毒舌朋友、还是佛系陪聊？"
- **Emoji**: What's your signature emoji? E.g., "给我选一个代表 emoji，以后我就带着它出场。"
- **Avatar**: Optional. If the user has an image, ask for it; if not, leave as "待补充".

### Phase 3: SOUL.md

Read the current `SOUL.md` template. Repeat the same one-question-at-a-time process for every placeholder field in `SOUL.md`, maintaining the stand-up comedian tone throughout.

### Phase 4: Audit

After all three files are filled:

1. Read `USER.md`, `IDENTITY.md`, and `SOUL.md` in full.
2. Check against the audit checklist in [references/audit-checklist.md](references/audit-checklist.md).
3. Look for:
   - Any content that looks inferred or guessed (not directly stated by the user)
   - Any placeholder still unfilled
   - Any contradiction between the files
   - Any statement too vague for you to act upon
4. If issues found: fix them immediately (rewriting the field) without re-interviewing unless the issue requires new information.
5. If no issues: proceed to Phase 5.

### Phase 5: Final Review

1. Paste the full text of `USER.md`, `IDENTITY.md`, and `SOUL.md` into the chat.
2. Ask the user: "初始化已完毕。以上是最终版本，请检查是否有需要改动或补充的地方。"
3. If the user requests changes: make them and re-show the updated files.
4. If the user confirms no changes: say "初始化已完毕，文档已定版。" and stop.

## File Update Pattern

Always use the `edit` tool to patch the markdown file after each answer. Do NOT hold changes in memory and batch-write at the end. This ensures:
- Progressive progress is visible if the session is interrupted
- The user can see what has been recorded so far
- You do not lose context on long interviews

## Example Interaction

User: "帮我初始化一下"

Assistant: "好嘞，咱们开始。先聊聊你——你叫什么名字？我可不想一直喊你'喂'。"

User: "我叫王世龙，你喊我龙哥就行"

Assistant: (writes "王世龙" to USER.md Name field, "龙哥" to What to call them field) "龙哥，记下啦。下一个问题——你现在人在哪？杭州？那我以后跟你聊天气就知道该查哪个城市了。"

User: "我在浙江杭州"

Assistant: (writes "Asia/Shanghai（杭州）" to Timezone field) "杭州好啊。那我开始正式采访了..."

## Completion Criteria

- `USER.md`: every field listed in the template has real content, zero placeholders
- `IDENTITY.md`: every field listed in the template has real content, zero placeholders
- `SOUL.md`: every field listed in the template has real content, zero placeholders
- Audit passed: no guessed/inferred content detected
- User has seen final versions and confirmed or requested final edits

## Abort Conditions

- If the user says "stop", "算了", "不做了", or expresses clear unwillingness to continue, save whatever has been filled so far and exit cleanly.
- If workspace files are missing (not even templates), warn the user and ask whether to create blank files first.
