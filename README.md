# crux

A Piton package that provides skills for working with Piton.

It needs piton 0.2.8 or newer, for `project-instruction`.

| Skill | What it does |
| --- | --- |
| `crux-spec-describe` | Takes descriptions and statements about what to build, one at a time, and writes each one into the specification. After each statement it places the requirement, resolves conflicts with the user, refactors to keep the specification simple, validates the build, and asks for the next statement. |
| `crux-spec-develop` | Turns an idea, a feature request, a technical question or a high-level requirement into a specification. It researches what is uncertain, decomposes the work, and asks a short, budgeted series of questions. It also writes feature proposals, which stay proposals until accepted. For a new project it writes an initial specification, then lets the user accept it or keep refining it in rounds. |
| `crux-spec-style` | Gives the rules for clean Piton specifications: structure, modules, reuse, inheritance, prose and refactoring. Used whenever `.pi` source is written, changed, refactored or reviewed. A refactor must leave the generated output unchanged except for headings and section order. |

The package is installed with the Piton package manager and compiled by the consuming
project's own Belay configuration, so it works with whichever adapters
(Claude Code, Codex, OpenCode) that project enables.

## Install

From the consuming project (where its `piton.config.pi` lives):

```bash
piton tether <git-url-of-this-repository>
```

This installs the package's `spec/` tree into `tethers/crux/`
and records it in `.piton/tether.lock`. To choose only this package
when the repository offers several, list it under the URL in the
consuming project's `dependencies`:

```piton
dependencies:
    - <git-url-of-this-repository>
        packages: [crux]
```

## Use

Import the skills you want from the package entry and re-export them
from your project's entry file, so your build emits them:

```piton
from crux import CruxSpecDevelop
export CruxSpecDevelop
```

or take everything the package exports:

```piton
from crux export *
```

The package also exports `UseCruxSpecStyle`, a project instruction. It
tells the agent to load `crux-spec-style` before it changes any `.pi`
file. `from crux export *` includes it. If you import names one by one,
import and export it too:

```piton
from crux import CruxSpecStyle, UseCruxSpecStyle
export CruxSpecStyle
export UseCruxSpecStyle
```

Then run `piton build` in the consuming project. Each skill is emitted
by the consuming project's adapters into that tool's skill directory.

## Layout

| Path | Purpose |
| --- | --- |
| `piton.config.pi` | Project config: source root, entry, Belay preview build, and the `crux` package declaration. Not installed. |
| `spec/index.pi` | Package entry. Everything a consumer can import is re-exported here. |
| `spec/skills/index.pi` | Skills index. Re-exports each skill family's index. |
| `spec/instructions/` | Project instructions, one per file, with `index.pi` re-exporting them. Belay writes each one to the instruction file at the consuming project's root. |
| `spec/skills/spec/` | Specification skills (`crux-spec-*`), one per file, named after the skill anchor, with `index.pi` re-exporting them. |
| `spec/lib/InteractiveSpecSkill.pi` | Abstract base of the skills that talk with the user (`crux-spec-describe`, `crux-spec-develop`). It reserves a `workflow` slot first, so each skill's own steps render before the shared sections, then adds the reply rules (ASD-STE100, reply shape, collaboration) and tells the agent to load `crux-spec-style`. |
| `spec/lib/AsdSte100.pi`, `PitonFluency.pi`, `WorkingWithPiton.pi` | Shared fragment anchors. Each holds one `rules` property that skills embed. |
| `spec/skills/spec/CruxSpecStyle.pi` | The style skill. It embeds every spec rule fragment, and it is the only skill that does. Its rules cover Piton source only and do not change how the agent replies. |
| `spec/lib/spec/` | The spec-writing rules, one fragment anchor per file (`SpecStructure`, `SpecOrganization`, `SpecReuse`, `SpecInheritance`, `SpecProse`, `SpecExpressions`, `SpecRefactoring`). Each is the single source of its rules. |
| `spec/tests/` | `piton test` tests, one per file, judged against the spec. `lib/index.pi` holds their shared base and context. Consumers skip them, because tests in `tethers/` do not run. |

Only the tree under the package `root` (`spec/`) is installed into
`tethers/crux/`. The adapters in `piton.config.pi` only drive
this repository's own preview build; they are not part of the package.

## Develop

```bash
piton check
piton format --check
piton build
piton reach
piton test
```

Generated output (`.claude/`, `.codex/`, `.agents/`, `.opencode/`,
`dist/`) is derived from the `.pi` source. Never hand-edit it; change
the `.pi` files and rebuild.
