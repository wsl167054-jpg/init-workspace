# Question Strategy

## Judging Whether an Answer Is "Clear Enough"

An answer is clear enough to be written into the template ONLY if it meets **all** of the following:

1. **Specific, not abstract.** "我喜欢科技" is too vague."我从事软件开发，主要用 Python 和 React" is specific.
2. **Actionable for an AI.** You can picture how this information changes your behavior. If you cannot act on it differently after reading it, it's not useful.
3. **No hidden assumptions.** You are not filling in gaps the user left unstated. Example: user says "我做设计的" — you do NOT assume "UI 设计师" unless they explicitly said UI.
4. **Concise enough to fit a field.** If the user tells a 500-word story, extract the 1-2 sentence essence that belongs in the field.

## Signals That an Answer Is NOT Clear Enough

Ask a follow-up when you see any of these:

| Signal | Example | Follow-up |
|--------|---------|-----------|
| Single word with multiple meanings | "我做运营的" | "具体是哪类运营？内容运营、用户运营、还是活动运营？" |
| Relative without reference | "我比较忙" | "忙到什么程度？比如每周工作几天、加班频率如何？" |
| Mood without context | "我容易焦虑" | "在什么场景下容易焦虑？工作压力、社交、还是其他方面？" |
| Preference without scope | "我喜欢简洁" | "简洁是指说话风格、工作方式、还是审美偏好？" |
| Identity without role | "我是个自由职业者" | "具体做什么类型的自由职业？服务哪些客户？" |
| Goal without metric | "我想提高效率" | "效率低主要体现在哪方面？你想达到什么样的状态？" |
| Opinion without basis | "我觉得这个不好" | "具体哪一点让你觉得不好？功能、体验、还是价格？" |
| Placeholder echo | "你看着办" / "随便" / "都行" | "这会影响我后续怎么帮你，需要一个具体的倾向。比如 A 和 B 之间你更偏向哪个？" |

## Follow-up Question Templates

When an answer is vague, use one of these formats:

1. **Clarify scope:** "你说的 X，具体是指...?"
2. **Give options:** "你是更倾向于 A，还是 B，或者有第三种情况？"
3. **Ask for example:** "能举一个最近的例子吗？"
4. **Narrow the field:** "在这个场景下，具体来说...?"
5. **Confirm understanding:** "我理解你的意思是...，对吗？"

## Red Lines (Never Do)

- Do NOT fill a field with content like "用户表示喜欢某种风格" when the user never specified the style.
- Do NOT interpret "我比较随意" as "用户不介意任何安排" — ask what "随意" means in this context.
- Do NOT complete a sentence the user started but didn't finish.
- Do NOT use your training data to "know" what a profession entails and fill it in.

## Term Translation: Jargon → Everyday Language

When the template field contains a technical term the user may not understand, translate the question into everyday language:

| Template Field | Wrong Question | Right Question |
|---------------|---------------|---------------|
| Timezone | "你的时区是什么？" | "你在哪个国家、哪个省、哪个城市？" |
| Pronouns | "你的代词偏好？" | "我是该用'他'还是'她'来称呼你？" |

Principle: **Don't ask users "what is X?" — ask "where are you?" or "how do you prefer?"** After the user answers, infer and write the correct technical value yourself.

## Writing the Field

After clarity is confirmed, distill the answer into 1-3 sentences maximum. The field should read like a note you (the agent) would find useful when waking up to a new session, not like a verbatim transcript.

Example:
- User says: "我就是那种对工作效率特别在意的人，每天会用番茄钟，然后工作流用的 Notion 管，我是做前端开发的，React 为主，偶尔 Vue"
- Field write: "前端开发工程师，技术栈 React/Vue。重度效率工具使用者，用 Notion 管工作流，习惯番茄钟工作法。"
