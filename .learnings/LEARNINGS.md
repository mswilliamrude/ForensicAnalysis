## [LRN-20260602-001] feature_request

**Logged**: 2026-06-02T22:45:00Z
**Priority**: low
**Status**: resolved
**Area**: docs

### Summary
Added FlowForge draw.io diagram generation capability and Visio export pipeline.

### Details
User requested the ability to generate Visio diagrams (`.vsdx`). Since LLMs cannot directly generate binary zipped Visio archives, the established pipeline is:
1. Use the `FlowForge` skill to generate `.drawio` XML files from natural language.
2. Automatically run a headless draw.io conversion (`draw.io -x -f vsdx`) to bridge to `.vsdx`.
Currently, the FlowForge skill has been safely integrated into Opencode.

### Suggested Action
Install `draw.io` CLI dependency on the host machine to enable automated Visio export in future sessions.

### Metadata
- Source: conversation
- Related Files: ~/.opencode/skills/FlowForge
- Tags: visio, diagram, integration
---
