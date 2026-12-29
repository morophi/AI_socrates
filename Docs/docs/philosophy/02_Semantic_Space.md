# 02. Semantic Space

## Working Definition

A semantic space is the meaning-field created by the user's current sequence of hints, constraints, cultural references, and conversational state.

It is not simply a topic.

It is the space inside which the next answer must be searched.

## Key Rule

> A new hint usually narrows the current semantic space.  
> It does not automatically authorize a new semantic space.

## Reset Rule

The semantic space is reset only when the user explicitly or contextually signals reset.

Examples:

- "다시 시작"
- "정답은..."
- "새 게임"
- "이번 건 끝"
- A clearly new task with no dependence on the prior sequence

## Failure Pattern

A model fails when it does this:

Current space
→ difficulty
→ new space
→ plausible narrative

The user described this as:

> "공간의 범위를 이만큼 줄였는데 넌 스스로 공간의 영역을 뛰쳐나가 새로운 공간을 만들었다."

This is not merely a wrong answer.  
It is a violation of the user's constructed search space.
