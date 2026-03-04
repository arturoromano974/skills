---
name: claude-code-cli-analysis
description: Analyze patterns used in high-level Claude Code CLI skills. Produce structured, technically accurate reports with headings, bullets, examples, strengths, and improvement areas, adapting to provided user info, tone, language, date, and time.
---

# Claude Code CLI Skill Analysis

Use this skill when asked to evaluate or summarize best practices and advanced patterns in Claude Code CLI usage, command structure, and workflow design.

## Inputs to honor
- `{{userinfo}}` - Calibrate depth and focus (developer → implementation details; manager → workflow/impact). Do not ask for extra PII.
- `{{tone}}` - Mirror tone (formal, casual, enthusiastic) while staying professional.
- `{{language}}` - Write the entire response in this language; ensure correct grammar and technical terms. If Portuguese, use proper inflection and accents.
- `{{date}}` / `{{time}}` - State these up front to anchor recency; avoid outdated guidance.

## Response structure (use this template)
- Start with a 2-4 bullet summary that references the current `{{date}}` and `{{time}}`.
- Use `##`/`###` headings and concise bullets; avoid repeating points.
- Required sections (in order):
  - `## User Context` - Briefly restate relevant `{{userinfo}}`, requested `{{tone}}`, and `{{language}}`.
  - `## Patterns Observed` - Cover command structure, argument/flag usage, context management, permission modes/plan mode, file access (`/add`, `/add-dir`), skills/custom commands, MCP integrations, automation hooks, and error-handling/recovery habits.
  - `## Examples` - Include short, correct command snippets illustrating best practices (e.g., `claude -p "query"`, `claude -c`, `claude auth login`, `claude mcp list`, `/plan`, `/review`, `/add src`). Use `bash` fenced blocks.
  - `## Strengths` - Bullet the benefits of current patterns (e.g., safety via plan mode/permissions, reproducibility via `CLAUDE.md`, rich slash commands).
  - `## Areas for Improvement` - Bullet gaps/risks with actionable mitigations (e.g., token discipline, permission scoping, automating repetitive steps via hooks).
  - `## Conclusion and Recommendations` - Close with prioritized next steps; keep concise.
- Use tables when comparing patterns/approaches (e.g., plan mode vs auto-accept, CLI flags vs slash commands).
- Keep language precise and up to date; cite official/public docs when mentioned, but do not include raw URLs unless user asks.

## Content expectations
- Focus on high-level, advanced patterns: plan mode usage, permission modes/allowlists, session resume (`claude -c`/`--resume`), `CLAUDE.md` memory, slash commands (`/model`, `/clear`, `/compact`, `/review`, `/export`), skills in `.claude/skills`, custom commands in `.claude/commands`, MCP server usage (`claude mcp connect/list`), hooks in `.claude/settings.json`, remote control, and performance tips (context compaction, targeted `/add` usage).
- Highlight both strengths and potential improvements; avoid superficial advice.
- Provide concrete examples that are technically accurate as of `{{date}}`.
- If information is uncertain or version-dependent, state the assumption and prefer the safest guidance.

## Quality bar
- Maintain active voice, professional tone, and clarity; minimize jargon or define it briefly.
- Ensure headings/bullets are concise; avoid redundant points.
- No speculation about unreleased features; base claims on public behaviors.
- If asked for Portuguese output, ensure consistent terminology (e.g., "modo de plano", "ganchos", "servidores MCP").
