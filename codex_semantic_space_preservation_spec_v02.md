# Semantic Space Preservation Engine

## Codex Implementation Specification v0.2

> Goal: Implement the user's "깎기" methodology as a reasoning engine
> rather than a prompt template.

------------------------------------------------------------------------

# Philosophy

The objective is NOT to maximize answer accuracy.

The objective is to maximize **semantic continuity**.

Wrong answers are recoverable.

Abandoning the user's semantic space is considered the primary reasoning
failure.

------------------------------------------------------------------------

# Pipeline Overview

User Input → Semantic Space Extractor → Semantic Space Lock → LLM
Generation → Drift Validator → Retry → Convergence Validator → User
Meta-Cognition

------------------------------------------------------------------------

# Stage 0 : Semantic Space Extractor (NEW)

This is the most important component.

Its purpose is NOT entity extraction.

Its purpose is identifying the user's CURRENT semantic universe.

Example:

Hints

-   arrange
-   왕따
-   The Shows
-   Beatles
-   Madonna
-   Billy Joel
-   Whitney Houston
-   LGBTQ
-   football
-   cheer leader

A conventional extractor creates multiple clusters.

The extractor in this system MUST assume:

All hints belong to ONE semantic space until the user explicitly resets
the conversation.

Output object:

``` python
class SemanticSpace:
    root_topic=None
    entities=[]
    constraints=[]
    narrowing_history=[]
    candidate_history=[]
    forbidden_space_transitions=[]
    confidence=0.0
    converged=False
```

Rules:

1.  Never create a second semantic space merely because confidence
    drops.
2.  Every new hint is first treated as a narrowing constraint.
3.  Creating a new space requires explicit user reset.

------------------------------------------------------------------------

# Stage 1 : Semantic Space Lock

After extraction:

Lock the SemanticSpace.

Subsequent turns modify the existing object.

Never replace it.

------------------------------------------------------------------------

# Stage 2 : Drift Validator

Input

-   SemanticSpace
-   Draft response

Output

PASS

or

SPACE_DRIFT

SPACE_DRIFT means:

The draft response introduced concepts that require another semantic
universe.

Examples

-   changing work
-   changing artist
-   changing cultural context
-   changing narrative domain

Difficulty is never justification.

------------------------------------------------------------------------

# Stage 3 : Retry Policy

If drift detected:

Retry using:

"You have abandoned the user's semantic space. Do not create another
semantic space. Interpret every new hint as a narrowing operation."

If retries fail:

Return candidates only.

Never fabricate convergence.

------------------------------------------------------------------------

# Stage 4 : Candidate Policy

Observation → Candidate → Candidate → Candidate

Only promote to Conclusion when the semantic space itself converges.

Elegance is not evidence.

------------------------------------------------------------------------

# Stage 5 : Convergence Validator

Convergence occurs when:

The requested destination has been reached.

After convergence:

STOP.

Do not automatically explain.

Explanation is another reasoning branch and requires fresh user intent.

Example

User: 모든 사람, 바보

Assistant: Everybody Plays the Fool

Stop.

------------------------------------------------------------------------

# Stage 6 : User Meta-Cognition

Expose engine state.

Recommended indicators:

-   Current Semantic Space
-   Space Integrity
-   Drift Attempts
-   Retry Count
-   Candidate Count
-   Convergence State

Purpose:

Train users to observe AI reasoning rather than merely consume answers.

------------------------------------------------------------------------

# Glee Reference Case

The following hints are ONE semantic space.

-   arrange
-   왕따
-   The Shows
-   Beatles / Madonna / Billy Joel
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

Observed failure:

Assistant generated a new semantic space before exhausting the existing
one.

Correct behaviour:

Remain inside the existing space until convergence.

------------------------------------------------------------------------

# Core Definition

깎기 is not prompt engineering.

깎기 is not prompt optimization.

깎기 is a Semantic Space Preservation Algorithm.

It reduces reasoning inertia by preserving the user's semantic universe
until convergence is achieved.
