# Audit Checklist

## Step 1: Read Both Files Completely

Open `USER.md`, `IDENTITY.md`, and `SOUL.md` from the workspace and read every field.

## Step 2: Check for Brain-Filling (Guessed/Inferred Content)

Go through every sentence. For each one, ask: **"Did the user explicitly say this, or did I fill in the gap myself?"**

Common brain-filling patterns:

| Pattern | Example of Bad | Example of Good |
|---------|----------------|-----------------|
| Profession stereotype | "用户是律师，因此工作压力大、时间紧" | "用户是知识产权律师，主要处理专利诉讼" |
| Personality inference | "用户说内向，因此不喜欢社交" | "用户描述自己为内向，不主动参加超过5人的聚会" |
| Preference assumption | "用户用 Mac，因此偏好简洁设计" | "用户使用 MacBook Pro 作为主要工作设备" |
| Goal extrapolation | "用户想健身，因此目标是增肌" | "用户希望健身，目标是在 3 个月内能连续跑完 5 公里" |
| Location default | "用户在北京，因此用北京时间" | "用户常驻北京，时区 Asia/Shanghai" |
| Mood reading | "用户说还行，因此是满意" | "用户回复'还行'（需确认是满意还是敷衍）" |

If any brain-filling is found: **delete it immediately**. Replace with the user's exact wording if unclear, or mark as placeholder to re-interview.

## Step 3: Check for Unfilled Placeholders

Look for:
- Empty fields (nothing after the colon or heading)
- Placeholder text still present (e.g., "Name:", "Notes:", "(optional)")
- Fields with only formatting markers and no content

If found: return to the interview phase for that specific field.

## Step 4: Check for Contradictions

Compare `USER.md`, `IDENTITY.md`, and `SOUL.md` for conflicting statements:

- USER says "我脾气很好" but SOUL says "容易暴躁" → conflict
- USER says "喜欢简洁" but SOUL says "详细说明一切" → conflict
- USER timezone says Asia/Tokyo but they say "住上海" → conflict
- IDENTITY says "佛系陪聊" but SOUL says "毒舌吐槽" → conflict

If found: highlight to the user during the final review and ask which one is correct.

## Step 5: Check for Vague or Unactionable Content

Every sentence should pass the "so what?" test:

> If an alien AI read this field, would it know how to behave differently?

Examples of unactionable content to flag:
- "用户是个好人" → so what? How does this change your behavior?
- "用户喜欢好东西" → vague. What counts as "好"?
- "用户有时忙有时闲" → no pattern to act on.

If found: rewrite to be specific, or remove and re-interview if needed.

## Step 6: Final Format Check

- No markdown syntax errors
- No broken links or references
- Consistent heading levels
- Bullet lists properly formatted
- No trailing whitespace or empty sections

## Audit Result

After completing all 6 steps, produce a brief audit summary for yourself (not the user, unless issues are found):

- Placeholders remaining: [count]
- Brain-filled items found and removed: [count]
- Contradictions found: [count]
- Vague items flagged: [count]
- IDENTITY.md fields to refine: [count]

If count > 0 for any item, fix before proceeding to the final user review.
