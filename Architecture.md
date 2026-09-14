# Architecture

The Android process owns task input, routing, the agent loop, oversight, tool
dispatch, the overlay, retrieval, and persistent records. The model service
generates candidate responses and tools; it does not operate the phone directly.

```mermaid
flowchart LR
    U[User] --> A[Android runtime]
    A --> O[Overlay and oversight]
    A --> X[Accessibility observation and actions]
    X --> P[Other Android apps]
    A --> R[Local context and Room journals]
    A <--> M[External model endpoint]
    A <--> T[Optional MCP endpoints]
    B[Investigator browser] <--> S[Phone-hosted study portal]
    S --> A
```

## Execution modes

- **Normal:** retrieved guidance and model-selected tools pass through Android
  validation and oversight. Consequential operations require confirmation.
- **Study:** predefined task specifications supply actions, controlled error
  variants, and confirmation points. An active study session cannot fall through
  into the unrestricted normal agent on a nonmatching request.

Both paths reuse native Accessibility execution and the participant-facing
intervention controls. The portal displays briefings and questionnaires and
stores entered records on the phone; the browser does not execute study tasks.

## Source layout

| Directory | Purpose |
|---|---|
| `app/` | Android runtime, assets, database schemas, and tests |
| `docs/` | Maintained setup, operation, and system guides |
| `research/fixtures/` | Eight opt-in synthetic Android study apps |
| `research/study/specs/` | Six controlled task specifications |
| `research/evaluation/` | Retained technical evidence and historical model trials |
| `scripts/` | Normal and study build/installation helpers |

The bundled E5 embedding model supports local retrieval. Generative inference
occurs off-phone. Historical Python/ADB trial results are not a benchmark of
the current Android implementation.

See the versioned [architecture guide](https://github.com/cruv3/caddie/blob/main/docs/architecture.md).
