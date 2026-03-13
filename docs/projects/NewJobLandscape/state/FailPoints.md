# Fail Points: NewJobLandscape

## 2026-03-12

### FP-001: Subagent web search permissions
**Issue:** Three background research agents launched but could not access WebSearch/WebFetch due to permission scoping — tools loaded in main session were not available to subagents.
**Resolution:** Research was conducted directly in the main session using 15+ parallel web searches. No impact on deliverable quality.
**Prevention:** For future research-heavy tasks, conduct web searches in the main session rather than delegating to subagents.
