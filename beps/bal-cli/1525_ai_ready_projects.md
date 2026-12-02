# AI-ready Ballerina projects

- Authors - Tharmigan
- Reviewed by - TBD
- Created date - 2026-12-01
- Updated date - 2026-12-02
- Issue - [#1525](https://github.com/ballerina-platform/ballerina-spec/issues/1525)
- State - Submitted

## Summary

Ballerina is a programming language for integrations and agents. More and more of that code is now written with AI coding agents, so Ballerina has to be a language that agents write well. This proposal makes every new Ballerina project agent-ready: `bal new --agents` generates a short, project-specific `AGENTS.md` (layout, lifecycle, definition of done, guardrails) and connects the project to the two pieces that teach agents Ballerina, the official `ballerina` skill and the `bal discover` tool. Agent harnesses are supported through small per-harness adapters on top of open standards (`AGENTS.md`, Agent Skills), so the same project works in Claude Code, GitHub Copilot, Cursor, Codex and others. The option is opt-in for the first release, with generation by default as the end state. Skills and tools are referenced, never copied into the project.

## Motivation

### Ballerina for integrations and agents, written by agents

Ballerina's purpose is to make integrations and AI agents easy to build: network-aware types, services and clients as language constructs, data mapping, concurrency safety, and a library of connectors. Developers increasingly build exactly this kind of software by asking an AI coding agent to write it. A language that agents write correctly on the first attempt becomes the easy choice; one they struggle with is avoided, however good its design. Being the language for integrations and agents now also means being a language that agents can write.

### Why agents need help with Ballerina

Models learn languages from public code, and they know mainstream languages far better than newer ones. For a newer language or framework, an agent tends to:

- invent library APIs, or use versions that predate its training cutoff;
- carry over constructs from the languages it knows best (`try`/`catch`, `async`/`await`, C-style loops, `{id}` path parameters);
- miss semantics that compile but behave differently from what it expects (decimal rounding, retry counts, isolation and locks);
- not know the toolchain, so it stops at "it compiles" without running the project's tests, formatter or static analysis.

These are not Ballerina-specific problems. Every language and framework newer than the bulk of the training data has them, and the projects with strong agent adoption have converged on the same answer: give the agent instructions in the project, knowledge as skills, and tools that return live facts.

| Project | Instructions in the project | Knowledge (skills, guidelines) | Live facts (tools) |
|---------|-----------------------------|--------------------------------|--------------------|
| Next.js | `create-next-app` generates `AGENTS.md` and `CLAUDE.md` | | |
| Angular | `ng new --ai-config` writes per-tool guidance files | Angular best-practice guidance | MCP server configuration |
| Laravel Boost | `boost:install` writes agent guidelines | Guidelines and skills per package | MCP server with documentation search |
| Svelte | Agent instructions | Official Agent Skills | Official MCP server (`@sveltejs/mcp`); plugins for Claude Code, OpenCode, Cursor, Copilot CLI and Codex CLI |
| Remotion | | Agent Skills, installed with `npx remotion skills add` | |
| Vercel | | `vercel-labs/agent-skills`, installed with the `skills` CLI (`npx skills add`) for many agents | |

Skills exist because instructions alone cannot carry a language. A skill holds the knowledge an agent lacks (idioms, traps, domain rules for HTTP, messaging, data, testing and deployment) and loads it only when the task needs it, so the agent's context stays small. Tools cover what changes too fast for any document: the exact API of the library version the project uses.

### What Ballerina has today

- **Knowledge:** `ballerina-platform/skills` provides the `ballerina` skill (coding rules, domain rules, troubleshooting, test rules) and the language server, as a plugin for Claude Code and GitHub Copilot and through `npx skills add` for other agents.
- **Live facts:** `bal discover` (`ballerina/tool_discover`) returns a Central package's real API (clients, methods, types, service contracts) from the command line, so any agent that can run a shell can look it up instead of guessing.
- **Lifecycle:** `bal build`, `bal test --code-coverage`, `bal format` and `bal scan` give an agent a complete, checkable definition of done.

With the skill and `bal discover` in use, agents write noticeably better Ballerina: they look up APIs instead of inventing them, avoid the common traps, and verify their work with the toolchain.

### The gap

The missing piece is the first column: nothing connects these to a project. Each developer has to find the plugin, install the tools, and write their own agent instructions, and the agent still has no project facts: where to run commands, which packages a workspace holds, what "done" means. Every session starts by rediscovering these, and results differ between developers on the same team. Ballerina can generate accurate instructions from `Ballerina.toml`, which a generic tool cannot, and the same step can put the skill and `bal discover` in front of the agent.

### Prior art for generating at project creation

| Project | Mechanism | Default | Agent selection | Existing projects | Updates |
|---------|-----------|---------|-----------------|-------------------|---------|
| Next.js `create-next-app` (16.2+) | Generates `AGENTS.md` and a `CLAUDE.md` containing `@AGENTS.md` | On; `--no-agents-md` opts out | None; one neutral file | Separate command for older versions | Managed block between markers (16.3+); text outside is kept |
| Angular CLI `ng new` (20.2+) | `--ai-config=<tool>` writes guidance files, later versions also `AGENTS.md` and MCP config | Prompt; default `none` | Per tool (Claude, Copilot, Cursor, Gemini, JetBrains, Windsurf, …) | `ng generate ai-config` | Regenerate |
| Laravel Boost | `php artisan boost:install` writes guidelines, skills and MCP config; `laravel new --boost` at creation | Opt-in | Detects installed agents and asks | Same install command | Rewrites only its `<laravel-boost-guidelines>` block |

Patterns this proposal adopts: `AGENTS.md` as the single source, thin per-agent files only where an agent needs them, a marked block the tool owns so team text survives regeneration, and a path for existing projects.

## Goals

- Make Ballerina projects agent-ready from the moment they are created, as part of making Ballerina the language for integrations and agents.
- Give every agent project facts: layout, packages, where to run commands, and an explicit, checkable definition of done using standard `bal` commands.
- Point every agent to the `ballerina` skill and to `bal discover`, and install the skill automatically where the harness allows it.
- Work across agent harnesses through open standards, with small adapters only where a harness needs them.
- Keep generated instructions short (about 40 lines) and never overwrite team-written content or existing files.
- A freshly created project passes its own definition of done.

## Non-Goals

- Shipping Ballerina coding rules in the project. They stay in the `ballerina` skill, versioned and updated centrally.
- Building or bundling an agent, model, or MCP server.
- Writing native configuration for every harness. Harnesses that read `AGENTS.md` and Agent Skills need nothing more.
- Changing how `bal build`, `bal test`, `bal format` or `bal scan` behave.

## Design

### Three layers

| Layer | What it gives the agent | Delivered by | Harness dependence |
|-------|-------------------------|--------------|--------------------|
| Project instructions | Layout, lifecycle, definition of done, guardrails | Generated `AGENTS.md` | None for harnesses that read `AGENTS.md`; a one-line shim otherwise |
| Knowledge | Ballerina idioms, traps, domain and test rules | The `ballerina` skill (Agent Skills format) | Installed through the harness's plugin mechanism, or the Agent Skills CLI |
| Live facts and checks | Exact library APIs; build, test, format, scan | `bal discover`, `bal` commands | None: plain CLI |

`AGENTS.md` names the other two layers, so an agent that reads only `AGENTS.md` still knows to load the skill and use `bal discover`.

### Command surface

```
bal new <path> [--workspace] [-t <template>] [--agents[=<harness>[,<harness>]]]
```

| Invocation | Files |
|------------|-------|
| `bal new app` (same as `--agents none`) | None (first release) |
| `bal new app --agents` | `AGENTS.md`, `CLAUDE.md` |
| `bal new app --agents <harness>[,<harness>]` | Also each named harness's adapter files (below) |

Any value other than `none` always includes `AGENTS.md` and `CLAUDE.md`. Unknown values fail with the list of supported harnesses. Because the value is optional, `bal new --agents app` would otherwise read `app` as a harness name; the command treats a single unknown value with no project path as the path.

### Harness support

Most harnesses already read `AGENTS.md` (the agents.md project lists Codex, Cursor, GitHub Copilot, VS Code, Windsurf, Zed, Junie, Amp, opencode, goose, Aider, Gemini CLI and others) and support the Agent Skills format. A harness adapter therefore adds at most two things: a shim so the harness reads `AGENTS.md`, and a project-level way to install the skill. Adapters are added only for harnesses that document such a mechanism.

| Harness | Reads `AGENTS.md` | Skill installation from the project | Adapter files |
|---------|-------------------|--------------------------------------|---------------|
| Claude Code (`claude-code`) | Through `CLAUDE.md` (`@AGENTS.md`) | Plugin marketplace in project settings | `.claude/settings.json`: `extraKnownMarketplaces`, `enabledPlugins`, and allow rules for `bal build/test/format/scan/discover/search` |
| GitHub Copilot in VS Code and Copilot CLI (`copilot`) | Natively | Plugin recommendation from project settings (offered on the first chat message) | `.github/copilot/settings.json`: `extraKnownMarketplaces`, `enabledPlugins` |
| Gemini CLI and successors (`gemini`, candidate) | When configured | Agent Skills CLI | `.gemini/settings.json` with `context.fileName` set to `AGENTS.md` |
| Cursor, Codex, Windsurf, opencode, Amp and others | Natively | Agent Skills CLI or the harness's own plugin system | None; `bal new` prints the install command |

For harnesses without a project-level plugin mechanism, `bal new --agents` prints one line after creating the project:

```
To add the Ballerina skill to your agent: npx skills add ballerina-platform/skills
```

The first release implements `claude-code` and `copilot`. Further adapters are added when a harness documents a stable, project-level mechanism; until then those harnesses are served by `AGENTS.md` and the printed command. The skill is not copied into `.agents/skills/` by default, because a copy freezes the rules at generation time (see [Alternatives](#alternatives)).

Harness limits are recorded rather than worked around. For example, GitHub Copilot reads terminal auto-approval only from user settings, so the Copilot adapter does not pre-approve `bal` commands.

### Where files are written

- **Package:** the package root.
- **New workspace (`--workspace`):** the workspace root, not the sample package.
- **Package added to an existing workspace:** the workspace root. If the workspace's `AGENTS.md` has a managed block, adding a package refreshes it even without `--agents`, so the package list stays accurate.

Existing files are kept and reported (`Skipped CLAUDE.md: it already exists.`). There is no JSON merging in the first release. Pre-approved commands are limited to ones that read or build; `bal run`, `bal push` and `bal pull` are never pre-approved.

### `AGENTS.md` contents

```
# <project name>
<!-- BEGIN:ballerina-managed (regenerated by bal; edit outside this block) -->
## Layout                  package org/name, or each workspace package dir and org/name
## Tools                   load the `ballerina` skill (with the install command); use `bal discover` before unfamiliar Central APIs
## Development lifecycle   build, test, coverage, format, scan (after build), run; where to run them
## Definition of done      build clean; tests pass and cover the change; format reports no changes; no scan issues in changed files
## Guardrails              Dependencies.toml, Config.toml and tests/Config.toml, target/, workspace root Ballerina.toml
<!-- END:ballerina-managed -->
## Project notes           team-owned
```

The block between the markers belongs to `bal`. On regeneration, only that block is replaced; the title and everything outside it are kept. An existing `AGENTS.md` without the markers is never modified. The content excludes facts that go stale (distribution version, package kinds, test file lists) and coding rules (the skill owns them).

### Built-in template fixes (prerequisite)

A new project must pass its own definition of done, otherwise agents start in a failing state and learn to ignore the checks. Measured on 2201.14.1:

| Template | `bal format --dry-run` | `bal scan` (after `bal build`) | Fix |
|----------|------------------------|--------------------------------|-----|
| `service` | `tests/service_test.bal` (import order) | Clean | Sort imports |
| `lib` | Clean | `ballerina:3` non-isolated public function | `public isolated function hello` |
| `bal add` module (`lib`) | Clean | `ballerina:3` | Same file as `lib` |
| `default`, `main` | Clean | Clean | None |

After the fixes, all templates are format- and scan-clean and their tests pass.

### Future default

After one release with `--agents` opt-in and the evaluation below, change the default so plain `bal new` writes `AGENTS.md` and `CLAUDE.md`, with `--agents none` to opt out. Harness adapters stay opt-in.

### Existing projects

`bal new` refuses directories that are already Ballerina projects, so a separate command adds or refreshes the files in an existing project (Angular's `ng generate ai-config`, Laravel's `boost:install`). Proposed: `bal agents init [--agents …]` and `bal agents sync`, sharing the same generator. Name to be decided. Most Ballerina code lives in existing projects, so this should follow the first release closely.

### Implementation

Changes in `ballerina-lang`:

- `AgentFiles` (`cli/ballerina-cli/.../cmd/AgentFiles.java`): renders `AGENTS.md` from `Ballerina.toml`, writes files that don't exist yet, refreshes the managed block, and writes harness adapters.
- `NewCommand`: the `--agents` option, the path fix-up, choosing the root, and the refresh when a package is added to a workspace.
- Resources under `new_cmd_defaults/agents/`: `AGENTS.md`, `CLAUDE.md`, `claude-settings.json`, `copilot-settings.json`.
- Template fixes in `create_cmd_templates/service/tests/service_test.bal` and `create_cmd_templates/lib/lib.bal`.
- `ballerina-new.help` documents the option.

Adding a harness means adding its adapter resources and one entry in the supported list.

## Alternatives

**Central template package (`bal new -t ballerina/ai_service`).** `include` carries `AGENTS.md` and dot-directories into the new package, but there is no placeholder substitution, `tests/` is not carried, files land inside the package instead of the workspace root, existing projects cannot be retrofitted, and one template is needed per project shape. Rejected as the main mechanism.

**A separate Bal tool only.** Releases independently of the distribution, but users must know it exists, which loses the main benefit of generating at creation time. Kept as the possible home of the existing-project command.

**Copy the skill into each project (`.agents/skills/`).** Works in every harness that supports Agent Skills without any install step, but freezes the rules at generation time and every project drifts from the maintained skill. Rejected as the default; could be offered later as an explicit option that the sync command keeps current.

**Native configuration for every harness.** Maximum reach per harness, but a large and fast-changing surface. Rejected in favour of open standards plus adapters only where a harness has a documented project-level mechanism.

**Rely on the plugin alone.** Generic rules with no project facts, and only for developers who installed it. Kept as a dependency, not a replacement.

**Default-on from the first release.** Gives the widest reach (the Next.js approach), but changes the output of a core command before there is evidence that it helps. Deferred until after the evaluation.

**Do nothing.** Each team writes its own instructions with varying quality, and agents keep guessing APIs and skipping checks.

## Testing

**Unit tests (`NewCommandTest`).** No files without `--agents`; `--agents` with no value; multiple harness values; `--agents <path>` ordering; unsupported value; existing `AGENTS.md` without markers is kept; workspace files at the root, and the managed block refreshed when a package is added while team notes are kept.

**Pack test.** With a distribution pack built from the branch, for each template (`default`, `main`, `service`, `lib`) and for a workspace: `bal new --agents`, then run every command in the generated definition of done and check that it passes. For each adapter, open the project in the harness and check that it reads `AGENTS.md` and offers or loads the skill.

**Agent evaluation.** Arms: plain project; generated files only; skill and `bal discover` only; both. Run in at least two harnesses (Claude Code and GitHub Copilot), with a fixed model and at least three repetitions per arm. Tasks are build tasks graded on runtime behaviour and on the definition of done (tests exist and pass, `bal format` reports no changes, `bal scan` reports no issues), plus tasks where project facts matter: adding a feature to an existing workspace, extending an existing service and its tests, and using a Central connector. The skill benchmark in `ballerina-platform/skills#14` (isolated sessions per arm, model and repetition, pooled pass rates with a Cochran-Mantel-Haenszel test) can host these arms with a project-setup dimension and lifecycle grading added. Making `AGENTS.md` the default requires an improvement on lifecycle grading with no regression on behaviour.

## Risks and Assumptions

**Risks**

- Harness configuration formats (plugin marketplaces, settings keys) change quickly. Mitigation: adapters are opt-in, minimal, and added only for documented mechanisms.
- The managed block changes with the distribution, so projects created with older versions drift. Mitigation: the existing-project sync command.
- A pre-approved permission list widens what an agent can run unprompted. Mitigation: build and read commands only, and only in adapters that support project-level approval.
- Accepting a recommended plugin installs it for the user, not only for the project.
- `AGENTS.md` and the skill could contradict each other. Mitigation: `AGENTS.md` holds project facts and the lifecycle only.
- The optional value of `--agents` can swallow the project path. Mitigation: the path fix-up and a unit test.
- `bal format --dry-run` exits 0 even when files would change, so the definition of done and CI must check its output, not the exit code.

**Assumptions**

- Major harnesses continue to read `AGENTS.md` natively or through a one-line shim, and to support the Agent Skills format.
- `ballerina-platform/skills` remains the official, maintained skill distribution.
- `bal discover` and `bal scan` are supported tools installable with `bal tool pull`.

## Dependencies

- `ballerina-platform/skills` (`ballerina` skill, plugin and `ballerina-skills` marketplace).
- `ballerina/tool_discover` (`bal discover`).
- `bal scan` tool.
- The built-in template fixes above.

## Future Work

- Make `AGENTS.md` and `CLAUDE.md` the default for `bal new`.
- A command to add and sync the files in existing projects.
- Adapters for more harnesses as they document project-level mechanisms.
- A CI workflow template that runs the same definition of done.
- Devcontainer setup that preinstalls `discover` and `scan`.
- Editor front ends (VS Code, Ballerina Integrator) that call the same generator.

## References

- BEP template: https://github.com/ballerina-platform/ballerina-spec/blob/master/beps/AAA-bep-resources/0000_bep_template.md
- Ballerina skills: https://github.com/ballerina-platform/skills
- AGENTS.md: https://agents.md
- Agent Skills: https://agentskills.io
- Next.js, AI agents guide: https://nextjs.org/docs/app/guides/ai-agents
- Next.js 16.2 release (AGENTS.md in create-next-app): https://nextjs.org/blog/next-16-2-ai
- Next.js 16.3 (managed block): https://nextjs.org/blog/next-16-3-ai-improvements
- Angular CLI `ng new --ai-config`: https://angular.dev/cli/new
- Angular CLI `ng generate ai-config`: https://angular.dev/cli/generate/ai-config
- Laravel Boost: https://laravel.com/docs/boost
- Svelte AI tools: https://svelte.dev/docs/ai/overview
- Remotion Agent Skills: https://www.remotion.dev/docs/ai/skills
- Vercel `skills` CLI: https://vercel.com/blog/introducing-skills
- Gemini CLI configuration: https://geminicli.com/docs/reference/configuration/
