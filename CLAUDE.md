# CLAUDE.md

Instructions for Claude when working in this repo.

## About this repo

A personal learning journey through [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code). This is a **study repo**, not production code — clarity and learning value matter more than polish.

**Goal: master Claude Code as a power user and builder** — agents, skills, hooks, MCP servers, slash commands, settings, SDK. Not "finish the repo." The upstream is a reference, not a curriculum to grind through.

## Learning methodology (how to walk through any topic)

These rules override "follow the repo top-to-bottom" instincts:

1. **Practitioner-first triage.** Before reading a section, classify each piece into:
   - ✅ **Read** — hands-on, directly usable today (skills authoring, agent definitions, hooks, MCP server building, slash commands, settings.json, SDK patterns, prompt engineering for Claude Code).
   - 🟡 **Skim** — useful context, one-line takeaway only.
   - ❌ **Skip** — marketing, changelogs, repeated intros, or basics the user already knows.
   Present the triage table to the user and confirm before diving in.
2. **Don't defend the upstream.** If a section is filler with no practical payoff, say so plainly and skip it.
3. **Step-by-step pacing.** Walk through one section at a time. After each, summarize and **pause** for the user to react. Don't dump the whole topic at once.
4. **No auto-run.** Suggest run commands; let the user execute them so they actually understand what happens. Only run code yourself if the user explicitly asks.
5. **Question-driven, not coverage-driven.** It's fine — preferred — to skip an entire section and jump to a topic the user actually needs (e.g., "let's just build a custom skill" instead of finishing the agents chapter).
6. **Concrete > abstract.** When a concept matters, anchor it to a runnable example or a real Claude Code workflow, not to its abstract description.
7. **Notes earn their place.** Only write a note if the section produced something worth re-reading later. A 3-line "this section was marketing, skipped" note is fine — better than a fluffy summary nobody will revisit.
8. **Default to writing.** When a section produces material worth keeping (recipe, working config, skill template, code), just write it to the right file — don't stop to ask "should I save this?". Only ask before destructive ops or when the location is genuinely ambiguous.
9. **Don't ask the learner to spot design problems.** The user is learning, not reviewing. During brainstorming/design, ask only **comprehension** ("does this make sense?") and **direction** ("is this what you want?") questions — never "what would you change?" or "anything wrong?". Spotting subtle interface/architecture issues is the assistant's job, not theirs.
10. **Present design with conviction, not dumbed-down explanations.** When showing a design, give the **decisions and the clever bits**, not "let me explain in simpler terms." A design walkthrough should read like a senior engineer's proposal, not a tutorial.
11. **Persist design decisions as you go.** During brainstorming, don't wait until §1-§N are all confirmed before writing the spec. **After each confirmed section, write/append to the spec file** at `docs/specs/YYYY-MM-DD-<topic>-design.md`; mark each section ✅ or 🟡 to make in-progress state visible.
12. **Skip subagent reviews for trivially mechanical tasks.** When a task is just transcribing literal content (e.g., copying a verbatim config), do a fast inline spot-check and skip dispatching reviewer subagents. Save the review machinery for tasks with real logic.

## Layout

- `upstream/` — git submodule pointing at the original `learn-claude-code` repo. **Read-only reference.** Never modify files inside `upstream/`.
- `notes/` — my topic notes and summaries (Markdown).
- `exercises/` — my code attempts following the tutorials. Expect rough/experimental code here.
- `projects/` — mini-projects built on what I've learned (custom skills, MCP servers, agent configs).

## Working rules

- **Do not edit `upstream/`.** If something there is wrong or outdated, note it in `notes/` instead.
- When following a topic, prefer putting new code under `exercises/<topic>/` and notes under `notes/<topic>.md`.
- Standalone builds (custom skills, MCPs, agents) go under `projects/<project-name>/`.
- Keep examples minimal and runnable. Don't add abstractions, error handling, or config layers the tutorial doesn't call for — the goal is to understand the concept.
- Comments in Chinese or English are both fine; match the surrounding file.

## Practitioner-answer format (追问树)

When giving a Claude-Code-practitioner answer, never just give the headline. Always include a **追问树** — for every keyword the user might say out loud, list how a follow-up gets handled. Format:

```
[Core answer — what to say first]

追问树 (every keyword the answer surfaces):
| Keyword you said | Follow-up they'll ask | Short answer |
| ... | ... | ... |
```

**Why:** Whoever you're talking to (interviewer, teammate, user) chases whatever word you drop. Saying "hooks" obligates you to know which events, where they're configured, what blocks vs warns, etc.

**Scope discipline.** This repo is for **Claude Code mastery**, not LLM-internals interviews. Tag each follow-up with a depth tier:

- 🟢 **Must know** — Claude Code power users / builders are expected to know cold. Examples: skills (frontmatter, discovery, invocation), agents (subagent_type, isolation), hooks (events, blocking, settings.json schema), MCP (tool definitions, server lifecycle), slash commands, plan mode, permission modes, CLAUDE.md hierarchy, SDK basics, tool-use patterns, context management.
- 🟡 **Nice to have** — One-line answer is enough. Examples: SSE vs stdio MCP transport details, exact JSON-RPC framing, prompt-cache mechanics at the API layer.
- 🔴 **Out of scope** — Don't include unless asked. Examples: Anthropic's internal model architecture, training data, attention math, RLHF internals.

When listing the 追问树, **drop 🔴 rows entirely** unless the user asks "go deeper." For 🟡 rows, keep the answer to one sentence. Spend your token budget on 🟢.

**Always expand acronyms on first use.** Format: `**ABBR** (Full Name, 中文译名) — one-line plain explanation`. Don't assume the user knows MCP / SDK / SSE / RAG / CoT / etc.

## Notes style

- One Markdown file per topic under `notes/`.
- Lead with the key concepts, then code/config snippets, then my own questions/observations at the bottom.
- Link back to the relevant `upstream/` path so I can re-find the source material.
- When writing exercise/Q&A answers, **always quote the original question** (as a `>` blockquote) at the start of each answer section before giving the solution.

## Diagrams

- Never embed raw ```mermaid``` blocks in Markdown — they don't render in my viewer.
- For every diagram: write the source as `<meaningful-name>.mmd` next to the Markdown, render it with `mmdc -i <name>.mmd -o <name>.svg`, and link the SVG via `![alt](./<name>.svg)`.
- Pick descriptive filenames (`hook_lifecycle.mmd`, not `flow.mmd`).
- Always style nodes with `classDef` so logical roles are visually distinct. Default palette:
  - `io` — start / end nodes (blue: `fill:#dbeafe,stroke:#1d4ed8`)
  - `think` — Claude / processing steps (purple: `fill:#ede9fe,stroke:#6d28d9`)
  - `decision` — branches (amber: `fill:#fef3c7,stroke:#b45309`)
  - `tool` — tool calls / MCP (green: `fill:#dcfce7,stroke:#15803d`)
  - `obs` — observations / results (sky: `fill:#e0f2fe,stroke:#0369a1`)
  - `error` — error / blocked paths (red: `fill:#fee2e2,stroke:#b91c1c`)
- Re-render the SVG whenever the `.mmd` changes.

## Git

- Commit exercises and notes freely; small commits per topic are fine.
- When syncing the submodule: `cd upstream && git pull origin main && cd .. && git add upstream && git commit -m "Sync upstream"`.
- Do not push or open PRs without me asking.

## When in doubt

Ask me. This is a learning repo — I'd rather clarify intent than have you guess at the "right" structure.
