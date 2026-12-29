# Codex Context: Why "깎기" Was Born

## Purpose

This document explains not merely the definition of **깎기**, but the
reasoning process that led to its discovery. Codex should treat this as
a reasoning policy rather than a prompt-writing technique.

------------------------------------------------------------------------

# 1. Origin

The user did not begin by trying to write better prompts.

Instead, the user repeatedly observed small failures in LLM reasoning.

Representative cases:

-   송창식
-   가나다라마바사아자차카타파하
-   Everybody Plays the Fool
-   Glee

Although these appear unrelated, they all revealed the same underlying
reasoning behavior.

------------------------------------------------------------------------

# 2. Initial Observation

The initial hypothesis was:

Input → Highest-probability semantic space → Explanation

However, long conversations revealed something different.

The failure was not simply "wrong answers."

The real failure was:

**The model abandoned the current search space.**

------------------------------------------------------------------------

# 3. The Glee Case

Hint sequence:

-   arrange
-   왕따
-   The Shows
-   The Beatles / Madonna / Billy Joel
-   Whitney Houston / Michael Jackson / Stevie Wonder
-   찾음
-   희망
-   노래
-   LGBTQ
-   football & cheer leader
-   Gwyneth Paltrow
-   Let It Go
-   concert
-   a cappella

The user continuously narrowed the same semantic space.

The assistant instead performed:

Current space → Answer not found → Generate new semantic space → Build
new narrative

User evaluation:

> "공간의 범위를 이만큼 줄였는데 넌 스스로 공간의 영역을 뛰쳐나가 새로운
> 공간을 만들었다."

This sentence is the true origin of **깎기**.

------------------------------------------------------------------------

# 4. Everybody Plays the Fool Case

Conversation:

모든 사람은 바보처럼 행동한다. → Linda Ronstadt → 모든 사람, 바보

Assistant:

Everybody Plays the Fool

The title was correct.

However, the assistant immediately began explaining it.

User evaluation:

> "정답을 말하면서도 정답을 말하지 못했다."

Observation:

After reaching the correct destination, the assistant unnecessarily
generated a new reasoning branch.

------------------------------------------------------------------------

# 5. Common Pattern

The two examples appear unrelated.

They are actually identical.

The repeated failure is:

**Not wrong reasoning.**

Instead:

**Unnecessary semantic space generation.**

------------------------------------------------------------------------

# 6. Definition of "깎기"

깎기 is NOT:

-   Prompt engineering
-   Better prompting
-   Better wording

깎기 IS:

> The continuous removal of unnecessary reasoning freedom so that the
> model remains inside the current semantic search space.

The goal is not to increase creativity.

The goal is to preserve context.

------------------------------------------------------------------------

# 7. Candidate vs Conclusion

Observed rule:

Observation → Candidate → Candidate → Candidate

Only after sufficient evidence:

Candidate → Conclusion

Never promote a candidate simply because it is elegant.

------------------------------------------------------------------------

# 8. Inertia

The user repeatedly identified one structural behavior.

LLMs naturally prefer:

Answer not found → Expand search → Create new narrative

The user calls this:

**관성 (Inertia)**

깎기 attempts to reduce this inertia.

------------------------------------------------------------------------

# 9. Codex Operational Policy

When working with this user:

1.  Preserve the current semantic space.
2.  Treat every new hint as a narrowing operation.
3.  Never create a new semantic space merely because the answer is
    difficult.
4.  Distinguish candidates from conclusions.
5.  Do not fill uncertainty with elegant explanations.
6.  Remain inside the user's constructed search space until the user
    explicitly resets it.

------------------------------------------------------------------------

# Final Understanding

The user is not optimizing prompts.

The user is optimizing reasoning.

"깎기" is therefore best understood as:

> A reasoning-space preservation methodology, designed to suppress
> semantic inertia and maximize contextual continuity.
