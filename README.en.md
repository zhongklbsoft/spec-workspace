# Spec Workspace

Chinese version: [README.md](README.md)

`Spec Workspace` is a copyable `SDD-Lite(Spec-Driven Development Lite)` template for AI-assisted projects. It uses a small set of Markdown files to keep module specs, task pools, feature proposals, and cross-session context in one place, reducing context loss, task drift, and untracked decisions.

It does not depend on a `CLI(Command Line Interface)`, `Schema`, `Hook`, or `CI(Continuous Integration)`. The core is only:

- Fixed entry points: `AGENTS.md` -> `spec-workspace/INDEX.md` -> `spec-workspace/WORKFLOW.md`
- A fixed workspace shape: `spec-workspace/modules/<module>/SPEC.md` + `CURRENT.md` + optional `features/<feature>/`

## Repository Layout

The outer repository is the template project used to publish and maintain this convention. The inner `spec-workspace/` directory is the workspace you copy into a real project.

When adopting the template, you usually copy only the root `AGENTS.md` file and the inner `spec-workspace/` directory. `README.md`, `README.en.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `SECURITY.md`, `LICENSE`, `.github/`, and `.gitignore` are for maintaining this template repository itself.

## When To Use It

- Your project is worked on by multiple AI assistants, multiple sessions, or multiple people over time.
- You want key tradeoffs, impact scope, validation plans, and rollback thinking recorded before implementation.
- You do not want extra runtime tooling, and prefer a lightweight documentation convention to preserve context.

## Copy Into A New Project

1. Download or clone this repository from GitHub.

2. Copy the following into the target project root:

```text
AGENTS.md
spec-workspace/
```

3. Replace the example content and project preferences using the checklist below.

4. On first use, read the files in this order:

```text
AGENTS.md -> spec-workspace/INDEX.md -> spec-workspace/WORKFLOW.md
```

## After Copying Checklist

- [ ] **Project preferences**: Replace the "Project preferences" section in `AGENTS.md` with the real project's communication, test, build, and commit conventions.
- [ ] **Module list**: Replace the example module in `spec-workspace/INDEX.md` with real module entries.
- [ ] **Example module**: Delete or rewrite `spec-workspace/modules/example/`.
- [ ] **Validation rules**: Replace the validation guidance in `AGENTS.md` with actual project commands and acceptance checks.
- [ ] **Team conventions**: Add language preferences, naming preferences, branch policy, or protected directories to `AGENTS.md` if needed.

## Directory Structure

```text
README.md                  # Chinese README, usually not copied into target projects
README.en.md               # English README, usually not copied into target projects
CHANGELOG.md               # Template release notes
CONTRIBUTING.md            # Contribution guide
SECURITY.md                # Security reporting notes
LICENSE                    # Open source license
.github/                   # Issue and PR templates
.gitignore                 # Ignore rules for this template repository
AGENTS.md                  # AI collaboration entry point, copied into the target project root
spec-workspace/
  INDEX.md                 # Project map: module list and active task index
  WORKFLOW.md              # SDD-Lite rules: tiers, state machine, stage gates
  _templates/              # Source templates for new modules and features
  modules/                 # Workspace modules
    example/               # Example module; delete or rewrite after copying
      SPEC.md              # Example module spec
      CURRENT.md           # Example task pool
      archive/             # Archive folder, created when needed
      features/
        example-feature/
          proposal.md      # Proposal: background, goals, non-goals, open questions
          requirements.md  # Requirements: scenarios, scope, acceptance criteria
          design.md        # Design: API, data, state, tradeoffs, rollback
          plan.md          # Plan: steps, validation, risks, wrap-up checklist
```

## Basic Usage

Treat it as a project collaboration manual, not as another tool. In daily work:

1. **Start a new session**: Ask the AI to read `AGENTS.md`, `spec-workspace/INDEX.md`, and `spec-workspace/WORKFLOW.md` before continuing the task.
2. **Find the module**: Use `INDEX.md(Project Index)` to find the module, then read its `SPEC.md(Module Spec)` and `CURRENT.md(Task Pool)`.
3. **Move a feature forward**: Clarify goals and tradeoffs in conversation first. Simple tasks can be done directly; complex tasks can be upgraded to `features/<feature>/proposal.md(Proposal)`.
4. **Wrap up and sync**: Move stable facts back into `SPEC.md`, update the task pool, and archive stable features under `archive/<feature>/` when needed.

Common phrases you can use with an AI assistant:

| You can say | Expected action |
| --- | --- |
| Read the project entry docs first | Read `AGENTS.md` -> `INDEX.md` -> `WORKFLOW.md` and build project context |
| Continue from the task pool | Read the target module's `SPEC.md`, `CURRENT.md`, and related feature docs before proceeding |
| Brainstorm first | Clarify goals, scenarios, boundaries, and tradeoffs before writing code or adding docs |
| Record this as a proposal | Create `proposal.md` under the target module's `features/<feature>/` directory |
| Go with your recommendation | Accept the AI's recommended tradeoff and update the relevant docs |
| Wrap up and sync docs | Move user-visible changes into `SPEC.md`, update `CURRENT.md`, and archive the feature if appropriate |

A typical flow:

```text
You: Read the project entry docs first, then continue from the task pool.
AI: Reads the entry docs, finds the active module and task, and suggests the next step.

You: Brainstorm this idea first. Do not implement yet.
AI: Discusses goals, scope, risks, and recommended tradeoffs.

You: Go with your recommendation and record this as a proposal.
AI: Writes the confirmed content into the feature proposal.md.
```

By default, a feature only needs `proposal.md(Proposal)`. Add `requirements.md(Requirements)`, `design.md(Design)`, or `plan.md(Plan)` only when user scenarios are complex, API/data/state changes are involved, or the work needs to continue across sessions.

## Maintenance Principles

- Documentation serves collaboration; it does not need to be ceremonially complete.
- If something can live in an existing entry point, do not create a new file for it.
- Stable project facts go into module `SPEC.md`.
- Current work goes into module `CURRENT.md`.
- Feature discussions, key tradeoffs, and execution plans go into the relevant `features/<feature>/` directory.
- Once a feature is stable, archive it under the module's `archive/<feature>/` directory and move user-visible changes back into `SPEC.md`.

## License

This template is released under the MIT License. See `LICENSE`. Contribution guidance is in `CONTRIBUTING.md`, and security reporting guidance is in `SECURITY.md`.
