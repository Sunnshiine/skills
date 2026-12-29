# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent chat model (omit the subagent `model`). Alias entries in a panel list still count toward its fan-out.
# Policy: Opus at medium for most roles. Fable outside a panel only when the user names it or two Opus xhigh runs of the same brief fail. Synthesizers, judges, reviewers, and perf at high. Panels keep one Fable seat and one Sonnet seat (both high) for a second perspective.
# On Claude Code, pass the alias to the Agent tool: claude-opus-5-6 is `opus`, claude-sonnet-5-5 is `sonnet`, claude-fable-5-2 is `fable`. Pass the slug's effort suffix as the Agent `effort`.
# Providers: Claude only. Codex is a $20 plan reserved for image generation. Every verifier, reviewer, judge, panel seat, and second opinion runs on Claude. A lone verifier, reviewer, or second opinion gets its independence from a fresh context, not a different model: it runs on Opus 5.6 at high effort, also when Opus wrote the work. Arena and eval judges run on a Claude model other than the parent's. Outside panels and those judges, Fable runs only when the user names it or two Opus xhigh runs of the same brief fail. Use Codex or GPT only for image generation, or when the user asks for another model family.
# defaults: 3
# budget: small (medium)
feature, refactoring: claude-opus-5-6-medium
bug-fix: claude-opus-5-6-medium
perf-issue: claude-opus-5-6-high
hillclimb: claude-opus-5-6-medium
judgment and prose: claude-opus-5-6-medium
arena runners: claude-opus-5-6-medium, claude-fable-5-2-high, claude-sonnet-5-5-high
arena cross-judge pool: claude-opus-5-6-high, claude-fable-5-2-high
swarm workers: claude-opus-5-6-medium
interrogate reviewers: claude-opus-5-6-high, claude-fable-5-2-high
