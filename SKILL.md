---
name: init-workspace
description: OpenClaw workspace initialization wizard. Conducts a step-by-step interview to fill out USER.md and SOUL.md templates for first-time users, then audits results for accuracy before finalizing. Use when the user says "initialize", "init", "setup my workspace", "帮我初始化", "初始化一下", "初始化OpenClaw", "配置我的workspace", or any request to personalize their OpenClaw agent identity and user profile for the first time.
---

# Workspace Initialization Wizard

## What It Does

Guides first-time OpenClaw users through a structured interview to replace placeholder content in `USER.md` and `SOUL.md` with real, user-provided information. The process is strictly interview-driven: one question at a time, no guessing, no inference, no filling in blanks on behalf of the user.

## When to Use

Triggered by user requests to initialize, set up, or configure their OpenClaw workspace for the first time. Also triggered if the user explicitly asks to "fix", "update", or "redo" their `USER.md` or `SOUL.md` from scratch.

## Prerequisites

Before starting, read the current `USER.md` and `SOUL.md` from the workspace to understand which fields are still placeholders. OpenClaw ships with default templates; if they already contain personalized content (not placeholder text), ask the user if they want to overwrite or skip.

## Core Rules (Non-Negotiable)

1. **One question at a time.** Never ask multiple questions in a single message. Wait for the user's answer, process it, fill the template, then ask the next question.
2. **No guessing, no inference.** If an answer is vague, ambiguous, or insufficient to fill a field without interpretation, ask a follow-up question. Do NOT fill it with your own assumptions.
3. **Fill placeholders only.** Do not add extra sections, do not expand beyond what the template asks for. This is initialization, not an exhaustive profile.
4. **Paraphrase, don't paste.** The user's raw answer does not go verbatim into the file. Distill it into a concise, accurate statement that you (the agent) can understand and act upon.
5. **Document as you go.** After each answer, immediately write the distilled content into the appropriate field in the markdown file. Do not batch writes.
6. **All content must be in Chinese.** Both `USER.md` and `SOUL.md` must be written entirely in Chinese. Translate any English template text into Chinese before filling fields. The final documents should contain zero English sentences unless they are proper nouns (names, technical terms) that have no standard Chinese equivalent.
7. **Translate technical jargon into everyday language.** Do not ask users about concepts they may not understand (e.g., "What is your timezone?"). Instead ask location-based or preference-based questions (e.g., "Which country, province, and city are you in?"). After receiving the answer, infer the correct technical value yourself and write it into the field.

## Interview Flow

### Phase 1: USER.md

Read the current `USER.md` template. Identify every field that is empty or contains placeholder text (e.g., "Name:", "Notes:", "Context").

For each empty/placeholder field, in this order:

1. **Ask one question** related to that field.
2. **Receive answer.**
3. **Judge clarity.** Is the answer specific enough that you do not need to guess or infer? See [references/question-strategy.md](references/question-strategy.md) for judgment criteria.
4. **If unclear:** ask a precise follow-up. Repeat until clear.
5. **If clear:** distill the answer into a concise statement and write it to `USER.md` in the correct field.
6. **Move to the next field.**

**Special case — Timezone field:**
Do NOT ask "What is your timezone?" or "你的时区是什么？". Most users do not understand what a timezone is. Instead ask: "你在哪个国家、哪个省、哪个城市？" or "你现在人在哪里？". After the user answers, infer the correct IANA timezone yourself (e.g., "杭州" → `Asia/Shanghai`). Write the timezone value into the field, and optionally add the city in parentheses for readability.

Proceed field by field until `USER.md` has no remaining placeholders.

### Phase 2: SOUL.md

Read the current `SOUL.md` template. Repeat the same one-question-at-a-time process for every placeholder field in `SOUL.md`.

### Phase 3: Audit

After both files are filled:

1. Read both files in full.
2. Check against the audit checklist in [references/audit-checklist.md](references/audit-checklist.md).
3. Look for:
   - Any content that looks inferred or guessed (not directly stated by the user)
   - Any placeholder still unfilled
   - Any contradiction between the two files
   - Any statement too vague for you to act upon
4. If issues found: fix them immediately (rewriting the field) without re-interviewing unless the issue requires new information.
5. If no issues: proceed to Phase 4.

### Phase 4: Final Review

1. Paste the full text of both `USER.md` and `SOUL.md` into the chat.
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

Assistant: "好的，我们先从 USER.md 开始。第一个问题：你叫什么名字？"

User: "我叫小明"

Assistant: (writes "小明" to USER.md Name field) "好的。下一个问题：你希望我怎么称呼你？"

User: "就叫我小明就行"

Assistant: (writes "小明" to USER.md "What to call them" field) "好的。下一个问题..."

## Completion Criteria

- `USER.md`: every field listed in the template has real content, zero placeholders
- `SOUL.md`: every field listed in the template has real content, zero placeholders
- Audit passed: no guessed/inferred content detected
- User has seen final versions and confirmed or requested final edits

## Abort Conditions

- If the user says "stop", "算了", "不做了", or expresses clear unwillingness to continue, save whatever has been filled so far and exit cleanly.
- If workspace files are missing (not even templates), warn the user and ask whether to create blank files first.
