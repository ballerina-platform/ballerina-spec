# AI-ready Ballerina projects

- Authors - Tharmigan
- Reviewed by - TBD
- Created date - 2026-12-01
- Updated date - 2026-12-03
- Issue - [#1525](https://github.com/ballerina-platform/ballerina-spec/issues/1525)
- State - Submitted

## Summary

Ballerina is a programming language for integrations and agents. More and more of that code is now written with AI coding agents, so Ballerina has to be a language that agents write well. This proposal makes every Ballerina project agent-ready: `bal new` generates a short, project-specific `AGENTS.md` (layout, lifecycle, definition of done, guardrails) by default, and `bal init` adds or refreshes the same files in an existing project. The files connect the project to the two pieces that teach agents Ballerina, the official `ballerina` skill and the `bal discover` tool. Agent harnesses are supported through small per-harness adapters on top of open standards (`AGENTS.md`, Agent Skills), so the same project works in Claude Code, GitHub Copilot, Cursor, Codex and others. `--no-agents` turns the generation off. Skills and tools are referenced, never copied into the project.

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
- **Lifecycle:** `bal build`, `bal test --code-coverage`, `bal format`, `bal scan`, and for libraries `bal pack` and `bal push`, give an agent a complete, checkable definition of done.

With the skill and `bal discover` in use, agents write noticeably better Ballerina: they look up APIs instead of inventing them, avoid the common traps, and verify their work with the toolchain.

### The gap

The missing piece is the first column: nothing connects these to a project. Each developer has to find the plugin, install the tools, and write their own agent instructions, and the agent still has no project facts: where to run commands, which packages a workspace holds, whether a package is an application or a library, what "done" means. Every session starts by rediscovering these, and results differ between developers on the same team. Ballerina can generate accurate instructions from `Ballerina.toml` and the package sources, which a generic tool cannot, and the same step can put the skill and `bal discover` in front of the agent.

### Prior art for generating at project creation

| Project | Mechanism | Default | Agent selection | Existing projects | Updates |
|---------|-----------|---------|-----------------|-------------------|---------|
| Next.js `create-next-app` (16.2+) | Generates `AGENTS.md` and a `CLAUDE.md` containing `@AGENTS.md` | On; `--no-agents-md` opts out | None; one neutral file | Separate command for older versions | Managed block between markers (16.3+); text outside is kept |
| Angular CLI `ng new` (20.2+) | `--ai-config=<tool>` writes guidance files, later versions also `AGENTS.md` and MCP config | Prompt; default `none` | Per tool (Claude, Copilot, Cursor, Gemini, JetBrains, Windsurf, …) | `ng generate ai-config` | Regenerate |
| Laravel Boost | `php artisan boost:install` writes guidelines, skills and MCP config; `laravel new --boost` at creation | Opt-in | Detects installed agents and asks | Same install command | Rewrites only its `<laravel-boost-guidelines>` block |

Patterns this proposal adopts: generation on by default with an opt-out (Next.js), `AGENTS.md` as the single source, thin per-agent files only where an agent needs them, a marked block the tool owns so team text survives regeneration, and a command for existing projects.

## Goals

- Make Ballerina projects agent-ready from the moment they are created, and let existing projects catch up with one command, as part of making Ballerina the language for integrations and agents.
- Give every agent project facts: layout, packages and their kind, where to run commands, and an explicit, checkable definition of done using standard `bal` commands.
- Point every agent to the `ballerina` skill and to `bal discover`, and install the skill automatically where the harness allows it.
- Work across agent harnesses through open standards, with small adapters only where a harness needs them.
- Keep generated instructions minimal (about 35 lines) and never overwrite team-written content or existing files.
- A freshly created project passes its own definition of done.

## Non-Goals

- Shipping Ballerina coding rules in the project. They stay in the `ballerina` skill, versioned and updated centrally.
- Building or bundling an agent, model, or MCP server.
- Writing native configuration for every harness. Harnesses that read `AGENTS.md` and Agent Skills need nothing more.
- Changing how `bal build`, `bal test`, `bal format`, `bal scan`, `bal pack` or `bal push` behave.

## Design

### Three layers

| Layer | What it gives the agent | Delivered by | Harness dependence |
|-------|-------------------------|--------------|--------------------|
| Project instructions | Layout, lifecycle, definition of done, guardrails | Generated `AGENTS.md` | None for harnesses that read `AGENTS.md`; a one-line shim otherwise |
| Knowledge | Ballerina idioms, traps, domain and test rules | The `ballerina` skill (Agent Skills format) | Installed through the harness's plugin mechanism, or the Agent Skills CLI |
| Live facts and checks | Exact library APIs; build, test, format, scan, pack | `bal discover`, `bal` commands | None: plain CLI |

`AGENTS.md` names the other two layers, so an agent that reads only `AGENTS.md` still knows to load the skill and use `bal discover`.

### `AGENTS.md` and the skill

The skill and `AGENTS.md` must not repeat each other. They split by what each can know:

| | The `ballerina` skill | `AGENTS.md` |
|---|---|---|
| Owns | How to work in Ballerina: language rules, idioms, commands and their options, troubleshooting | What applies to this project: layout, package kinds, where to run commands, the definition of done, guardrails |
| Loaded | When the task triggers it, if the skill is installed | In every session, by every harness that reads `AGENTS.md` |
| Changed by | The skill maintainers, for every project | The team, for this project (outside the managed block) |

The lifecycle and the definition of done belong in `AGENTS.md` rather than only in the skill for three reasons. The definition of done is project policy, not language knowledge: a team may require a coverage threshold or a clean scan, and it must be able to say so where the agent reads it. Project facts such as a workspace's packages or a library's release flow are unknown to a generic skill. And `AGENTS.md` is read in every session, in every harness, whether or not the skill is installed or triggered. The skill, in turn, defers to the project: before reporting done, it runs the definition of done from `AGENTS.md`, falling back to the standard checks when there is none.

`AGENTS.md` stays minimal. Research on repository context files found that they add cost and can make tasks harder when they carry unnecessary requirements, and recommends describing only minimal requirements ([Gloaguen et al., 2026](https://arxiv.org/abs/2602.11988)). The generated file therefore lists commands and checks without explaining them; the explanations live in the skill.

### Command surface

```
bal new <path> [--workspace] [-t <template>] [--agents=<harness>[,<harness>] | --no-agents]
bal init [--agents=<harness>[,<harness>]]
```

| Invocation | Result |
|------------|--------|
| `bal new app` | Creates the package with `AGENTS.md` and `CLAUDE.md` |
| `bal new app --agents=<harness>[,<harness>]` | Also each named harness's adapter files |
| `bal new app --no-agents` | No agent files |
| `bal init` in a package or workspace | Adds missing agent files and refreshes the managed block of `AGENTS.md` |
| `bal init --agents=<harness>` in a package or workspace | Also adds the named harness's adapter files |

`--agents` always takes a value, so a harness name can never be mistaken for the project path: `bal new --agents copilot app` and `bal new app --agents=copilot` both create `app` with the Copilot adapter. `--agents` and `--no-agents` together are an error, and an unknown harness fails with the list of supported ones. Both happen before anything is created.

When no harness is named, `bal new` and `bal init` print where to get the skill:

```
Added files for AI coding agents: AGENTS.md, CLAUDE.md.
To add the Ballerina skill to your agent, run 'npx skills add ballerina-platform/skills', or create the project with --agents=claude-code or --agents=copilot.
```

### Existing projects: `bal init`

`bal init` is today a deprecated command that creates a package in the current directory. This proposal gives it a new job and keeps the old one where it does not conflict:

- **Inside a package or workspace** (the current directory or any parent has a `Ballerina.toml`): add the agent files that are missing and refresh the managed block of `AGENTS.md`. In a workspace, or a package that belongs to one, the files go to the workspace root. If nothing changes, it prints `Files for AI coding agents are up to date.` Running it again after a distribution upgrade or a layout change brings `AGENTS.md` up to date. A package name argument and `--no-agents` are errors here.
- **Outside a project:** keep the deprecated behaviour of creating a package in the current directory, with its deprecation warning, and add the agent files unless `--no-agents` is given.

### Package kinds and template-aware content

The lifecycle depends on what a package is. Each package is classified from its default module's sources: a package with a `main` function or a service declaration is an **application**; otherwise it is a **library**. The same rule covers built-in templates (`main`, `service` and `default` are applications, `lib` is a library), Central templates (`-t org/package`), and existing projects under `bal init`, so the generated content never depends on how the project was created.

| Kind | Added to the lifecycle | Added to the definition of done | Added to the guardrails |
|------|------------------------|----------------------------------|-------------------------|
| Application | `bal run` to try the program manually; `bal build --cloud=docker` or `--cloud=k8s` to package it for deployment | | |
| Library | `bal pack`; `bal push --repository=local` to test the package from another project | `bal pack` succeeds, and public functions and types have documentation comments | Do not `bal push` to Ballerina Central or a custom repository unless asked; a release needs a new `version` |

A workspace lists the kind of each package and includes the sections for every kind it contains.

### Harness support

Most harnesses already read `AGENTS.md` (the agents.md project lists Codex, Cursor, GitHub Copilot, VS Code, Windsurf, Zed, Junie, Amp, opencode, goose, Aider, Gemini CLI and others) and support the Agent Skills format. A harness adapter therefore adds at most two things: a shim so the harness reads `AGENTS.md`, and a project-level way to install the skill. Adapters are added only for harnesses that document such a mechanism.

| Harness | Reads `AGENTS.md` | Skill installation from the project | Adapter files |
|---------|-------------------|--------------------------------------|---------------|
| Claude Code (`claude-code`) | Through `CLAUDE.md` (`@AGENTS.md`), generated by default | Plugin marketplace in project settings | `.claude/settings.json`: `extraKnownMarketplaces`, `enabledPlugins`, and the pre-approved commands below |
| GitHub Copilot in VS Code and Copilot CLI (`copilot`) | Natively | Plugin recommendation from project settings (offered on the first chat message) | `.github/copilot/settings.json`: `extraKnownMarketplaces`, `enabledPlugins` |
| Gemini CLI and successors (`gemini`, candidate) | When configured | Agent Skills CLI | `.gemini/settings.json` with `context.fileName` set to `AGENTS.md` |
| Cursor, Codex, Windsurf, opencode, Amp and others | Natively | Agent Skills CLI or the harness's own plugin system | None; `bal new` and `bal init` print the install command |

The first release implements `claude-code` and `copilot`. Further adapters are added when a harness documents a stable, project-level mechanism; until then those harnesses are served by `AGENTS.md` and the printed command. The skill is not copied into `.agents/skills/` by default, because a copy freezes the rules at generation time (see [Alternatives](#alternatives)).

### Pre-approved commands

Where a harness supports project-level approval (Claude Code), the adapter pre-approves the commands an agent needs to follow the definition of done, so it is not prompted at every step:

```json
"permissions": {
  "allow": [
    "Bash(bal build:*)", "Bash(bal test:*)", "Bash(bal format:*)",
    "Bash(bal scan:*)", "Bash(bal discover:*)", "Bash(bal search:*)"
  ]
}
```

The rule is: commands that build, test, format or analyse the project, or look up APIs. `bal test` runs the project's own tests, which is code the agent already writes and edits, and `bal format` rewrites only the project's source formatting. Commands that run the program, publish, download or install are never pre-approved: `bal run`, `bal pack`, `bal push`, `bal pull` and `bal tool`. Harness limits are recorded rather than worked around: GitHub Copilot reads terminal auto-approval only from user settings, so the Copilot adapter pre-approves nothing.

### Where files are written

- **Package:** the package root.
- **New workspace (`--workspace`):** the workspace root, not the sample package.
- **Package added to an existing workspace:** the workspace root. If the workspace's `AGENTS.md` has a managed block, adding a package refreshes it, so the package list stays accurate; with `--no-agents` only the refresh happens.

Existing files are never overwritten. An existing `AGENTS.md` without the managed block is left alone and reported; existing adapter files are reported when the user asked for them. There is no JSON merging in the first release.

### Generated `AGENTS.md`

For an application package (`bal new -t service orders`):

```markdown
# orders

<!-- BEGIN:ballerina-managed (regenerated by bal; edit outside this block) -->
## Layout

Application package `myorg/orders`. Submodules are in `modules/` and tests in `tests/`.

## Tools

- Use the `ballerina` agent skill for how to write, test and troubleshoot Ballerina. If it is not available: `npx skills add ballerina-platform/skills`.
- Read a Ballerina Central package's API with `bal discover` before using it, for example `bal discover package ballerinax/kafka`.
- `bal discover` and `bal scan` are Bal tools: install them with `bal tool pull discover` and `bal tool pull scan`.

## Lifecycle

Run commands from the package root.

- After each change: `bal build`, then `bal test`.
- Before finishing: `bal format`, `bal build`, then `bal scan`.
- Application packages: `bal run` to try the program manually (stop it when done); `bal build --cloud=docker` or `--cloud=k8s` to package it for deployment.

## Definition of done

- `bal build` has no errors, and `bal test` passes with tests for new or changed behaviour.
- `bal format --dry-run` prints `no changes.`
- `bal scan` reports no issues in changed files.

## Guardrails

- Add dependencies with an `import` and `bal build`. Do not edit `Dependencies.toml` or `target/`.
- `Config.toml` is git-ignored and may hold secrets. Put test values in `tests/Config.toml`.
<!-- END:ballerina-managed -->

## Project notes

<!-- Team conventions, the definition of done if it differs, external systems, and how to start local dependencies. -->
```

For a library package (`bal new -t lib util`), the layout says `Library package`, and these lines replace the application line:

```markdown
## Lifecycle
...
- Library packages: `bal pack` builds the package; `bal push --repository=local` publishes it to the local repository so another project can test it.

## Definition of done
...
- Library packages: `bal pack` succeeds, and public functions and types have documentation comments.

## Guardrails
...
- Do not run `bal push` to Ballerina Central or a custom repository unless asked. A release needs a new `version` in `Ballerina.toml`.
```

For a workspace, the layout lists each package and its kind, commands run from the workspace root, and a guardrail covers the root `Ballerina.toml`:

```markdown
## Layout

Workspace. The root `Ballerina.toml` lists its packages:

- `hello-service/` - `myorg/hello_service` (application)
- `util/` - `myorg/util` (library)

Each package keeps submodules in `modules/` and tests in `tests/`.
...
Run commands from the workspace root; it builds and tests every package. To target one package, pass its directory, for example `bal test hello-service`.
...
- The root `Ballerina.toml` holds only the `[workspace]` section. Add a package with `bal new <dir>` from the workspace root so it is registered there.
```

`CLAUDE.md` contains one line, `@AGENTS.md`.

The block between the markers belongs to `bal`. On regeneration, only that block is replaced; the title and everything outside it are kept, which is where a team records its own conventions or a stricter definition of done. The content excludes facts that go stale (distribution version, test file lists) and coding rules (the skill owns them).

### Built-in template fixes (prerequisite)

Every new project now starts with a definition of done, so every built-in template must pass it; otherwise agents start in a failing state and learn to ignore the checks. Measured on 2201.14.1:

| Template | `bal format --dry-run` | `bal scan` (after `bal build`) | Fix |
|----------|------------------------|--------------------------------|-----|
| `service` | `tests/service_test.bal` (import order) | Clean | Sort imports |
| `lib` | Clean | `ballerina:3` non-isolated public function | `public isolated function hello` |
| `bal add` module (`lib`) | Clean | `ballerina:3` | Same file as `lib` |
| `default`, `main` | Clean | Clean | None |

After the fixes, all templates are format- and scan-clean and their tests pass.

### Implementation

Changes in `ballerina-lang` (`cli/ballerina-cli`):

- `AgentFiles`: classifies packages, renders `AGENTS.md` from `Ballerina.toml` and the sources, writes files that don't exist yet, refreshes the managed block, and writes harness adapters.
- `NewCommand`: generation by default, `--agents=<harness>` and `--no-agents`, choosing the root, and the refresh when a package is added to a workspace.
- `InitCommand`: the existing-project path, with the deprecated package creation kept outside a project.
- Resources under `new_cmd_defaults/agents/`: `AGENTS.md`, `CLAUDE.md`, `claude-settings.json`, `copilot-settings.json`.
- Template fixes in `create_cmd_templates/service/tests/service_test.bal` and `create_cmd_templates/lib/lib.bal`.
- `ballerina-new.help` and `ballerina-init.help` document the options.

Adding a harness means adding its adapter resources and one entry in the supported list.

## Alternatives

**Opt-in first (`bal new --agents`), default later.** Lower risk for a core command, but few users would discover the option, which defeats the purpose. Rejected; `--no-agents` covers users who do not want the files.

**A new command for existing projects (`bal agents init` and `bal agents sync`).** Leaves `bal init` untouched, but adds a command users have to find, and two commands where one idempotent command is enough. Rejected in favour of `bal init`.

**Central template package (`bal new -t ballerina/ai_service`).** `include` carries `AGENTS.md` and dot-directories into the new package, but there is no placeholder substitution, `tests/` is not carried, files land inside the package instead of the workspace root, existing projects cannot be retrofitted, and one template is needed per project shape. Rejected as the main mechanism.

**A separate Bal tool only.** Releases independently of the distribution, but users must know it exists, which loses the main benefit of generating at creation time. Rejected.

**Copy the skill into each project (`.agents/skills/`).** Works in every harness that supports Agent Skills without any install step, but freezes the rules at generation time and every project drifts from the maintained skill. Rejected as the default; could be offered later as an explicit option that `bal init` keeps current.

**Native configuration for every harness.** Maximum reach per harness, but a large and fast-changing surface. Rejected in favour of open standards plus adapters only where a harness has a documented project-level mechanism.

**Rely on the skill alone.** Generic knowledge with no project facts or team policy, and only for developers who installed it. Kept as a dependency, not a replacement.

**Do nothing.** Each team writes its own instructions with varying quality, and agents keep guessing APIs and skipping checks.

## Testing

**Unit tests (`NewCommandTest`, `InitCommandTest`).**

- `bal new` creates `AGENTS.md` and `CLAUDE.md` by default, with the application or library content for the template, and prints the skill command.
- `--no-agents` creates no agent files; `--agents` with `--no-agents`, and an unknown harness, fail before anything is created.
- `--agents=claude-code,copilot` adds both adapters; `--agents copilot <path>` does not take the harness for the path.
- An existing `AGENTS.md` without markers is kept.
- In a workspace, the files are written at the root, each package is listed with its kind, and adding a package refreshes the managed block while team notes are kept.
- `bal init` in a package adds the files, adds an adapter on a second run, and reports up to date on a third; from a subdirectory it writes at the package root; from a workspace package it writes at the workspace root; `--no-agents` or a package name inside a project is an error; outside a project it creates a package with the deprecation warning and the agent files.

**Pack test.** With a distribution pack built from the change: run `bal tool pull scan` and `bal tool pull discover`, then for each template (`default`, `main`, `service`, `lib`) and for a workspace, create the project and run every command in the generated definition of done, and check that it passes. For each adapter, open the project in the harness and check that it reads `AGENTS.md` and offers or loads the skill.

**Agent evaluation.** Arms: no agent files; generated files only; skill and `bal discover` only; both. Run in at least two harnesses (Claude Code and GitHub Copilot), with a fixed model and at least three repetitions per arm. Tasks are build tasks graded on runtime behaviour and on the definition of done (tests exist and pass, `bal format` reports no changes, `bal scan` reports no issues), plus tasks where project facts matter: adding a feature to an existing workspace, extending an existing service and its tests, releasing a library locally, and using a Central connector. The skill benchmark in `ballerina-platform/skills#14` (isolated sessions per arm, model and repetition, pooled pass rates with a Cochran-Mantel-Haenszel test) can host these arms with a project-setup dimension and lifecycle grading added.

## Risks and Assumptions

**Risks**

- Generating files by default changes the output of a core command. Mitigation: the files are small, existing files are never overwritten, and `--no-agents` turns it off.
- Harness configuration formats (plugin marketplaces, settings keys) change quickly. Mitigation: adapters are opt-in, minimal, and added only for documented mechanisms.
- The managed block changes with the distribution, so projects created with older versions drift. Mitigation: `bal init` refreshes it.
- Pre-approved commands widen what an agent can run unprompted. Mitigation: only commands that build, test, format or analyse the project or look up APIs, only in adapters the user asks for, and never commands that run, publish, download or install.
- Accepting a recommended plugin installs it for the user, not only for the project.
- The package-kind rule is a heuristic. A library with a `main` function for examples is classified as an application. Mitigation: the team can correct the guidance outside the managed block.
- `AGENTS.md` and the skill could contradict each other. Mitigation: the split above; `AGENTS.md` holds project facts and policy only.
- Giving `bal init` a new meaning could surprise users of its deprecated behaviour. Mitigation: outside a project it behaves as before.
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

- A user-level setting to turn off agent files for all new projects, for example in `Settings.toml`.
- Adapters for more harnesses as they document project-level mechanisms.
- A CI workflow template that runs the same definition of done.
- Devcontainer setup that preinstalls `discover` and `scan`.
- Editor front ends (VS Code, Ballerina Integrator) that call the same generator.

## References

- BEP template: https://github.com/ballerina-platform/ballerina-spec/blob/master/beps/AAA-bep-resources/0000_bep_template.md
- Ballerina skills: https://github.com/ballerina-platform/skills
- AGENTS.md: https://agents.md
- Agent Skills: https://agentskills.io
- Gloaguen et al., Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents? (2026): https://arxiv.org/abs/2602.11988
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
