# Caddie

Caddie is an Android research prototype developed for the master's thesis
**Shared Autonomy: Designing User Oversight for LLM-Based Smartphone Agents**.
It makes smartphone automation visible and lets the user confirm, pause,
correct, and stop a run.

The existing [source repository](https://github.com/cruv3/caddie) is the
repository referenced by the thesis. The wiki is a navigation and orientation
guide. Detailed instructions remain versioned with the source: read the guides
from the same commit or release as the app you build.

## Start here

- [Getting started](Getting-started): requirements, build, and setup.
- [Architecture](Architecture): Android runtime, model service, tools, and modes.
- [Study replication](Study-replication): controlled trials, fixtures, and exports.
- [Privacy and security](Privacy-and-security): permissions and data boundaries.
- [Model backend](https://github.com/cruv3/caddie/blob/main/docs/model-backend.md).
- [Personal memory](https://github.com/cruv3/caddie/blob/main/docs/personal-memory.md).
- [Troubleshooting](https://github.com/cruv3/caddie/blob/main/docs/troubleshooting.md).

## Normal mode and study mode

Normal mode asks a separately operated model to select tools. Android validates
candidate calls, applies oversight, dispatches actions through Accessibility,
and checks their outcomes. The generative model is not bundled with the app.

Study mode executes predefined task sequences without model-selected action
variation. It compares three oversight conditions: confirmation at each
task-advancing step (C1), a final checkpoint (C2), and no mandatory confirmation
(C3). Action narration and voluntary intervention remain available in all three.
Normal mode is distinct from C3.

The study included 18 participants completing six cross-application tasks each.
Its findings concern oversight and participant-reported error detection; they
do not establish reliable completion of arbitrary tasks by the normal agent.

## License

Original code and documentation use
[Apache-2.0](https://github.com/cruv3/caddie/blob/main/LICENSE). Third-party assets
retain their own licenses, including CC BY-NC-SA 4.0 wake-word models. Read the
[third-party notices](https://github.com/cruv3/caddie/blob/main/THIRD_PARTY_NOTICES.md).
