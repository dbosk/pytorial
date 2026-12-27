# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Literate programming — read before editing

Source of truth lives in `.nw` files. The `.py`, `.md`, and `.tex` files
under `src/pytorial/` (including `src/pytorial/tutorials/`) are
**generated** by `notangle` and will be overwritten by `make`. Edit the
matching `.nw` file and re-run `make compile`.

Mapping:

- `src/pytorial/<name>.py` ← `src/pytorial/<name>.nw` (chapters: `pytorial`, `model`, `catalog`, `state`, `shell`, `run`, `cli`; the `pytorial` chapter tangles to `__init__.py`)
- `src/pytorial/tutorials/<name>.md` ← `src/pytorial/tutorials/<name>.nw`
- `tests/unit/test_<name>.py` ← `<<test [[<name>.py]]>>` chunks inside `src/pytorial/*.nw` (tangled by `tests/Makefile`)
- `doc/pytorial.pdf` ← `doc/pytorial.nw` + each chapter's woven `.tex`

The `literate-programming` skill must be activated before editing any `.nw`
file.

## First-time setup

```
git submodule update --init --recursive   # pulls makefiles/ (shared noweb + LaTeX rules)
poetry install
```

The `makefiles/` submodule is required — without it the top-level
`Makefile` cannot resolve `noweb.mk` / `tex.mk` / `subdir.mk`.

## Common commands

```
make                      # tangle, build wheel, run tests, weave PDF (default goal)
make compile              # tangle Python + build the wheel only
make test                 # tangle test files, then poetry run pytest -v
make doc/pytorial.pdf     # weave the documentation PDF
make distclean            # remove build/, dist/, *.egg-info
```

Run a single test after `make compile` and `make -C tests all`:

```
poetry run pytest tests/unit/test_run.py -v
poetry run pytest tests/unit/test_run.py::test_runs_a_shell_step -v
```

`make test` re-tangles before invoking `pytest`, so editing a `.nw` test
chunk and running `make test` is the canonical loop.

Run the CLI from the clone (without installing the wheel):

```
poetry run tutorial run using-tutorials
```

## Architecture (big picture)

The package surface is intentionally narrow and re-exported from
`src/pytorial/__init__.py`. Layering, lowest to highest:

- `model.py` — frozen `@dataclass` definitions: `Tutorial`, `TutorialStep`,
  `TutorialRun`, `StepTranscript`, `TextMatch`. Pure data, no I/O.
- `catalog.py` — `TutorialCatalog` plus `get_tutorial` / `get_tutorials`.
  Loads Markdown tutorials with YAML front matter from the packaged
  `src/pytorial/tutorials/` and the user's installed tutorial directory.
- `state.py` — `StateStore` / `ProgressState`. Persists per-tutorial run
  progress and transcripts under `platformdirs` user state directory
  (appname `pytorial`; state and installed tutorials under the legacy
  `tutorial` appname are adopted — moved — on first use). `start_run` /
  `latest_run` take an optional explicit workspace; the store never reads
  the process cwd itself.
- `shell.py` — `run_interactive_shell` / `run_scripted_shell`. PTY-backed
  step execution; this is what makes the tutorials "interactive". The
  interactive shell's PTY takes the window size of the real terminal
  (`copy_window_size` before bash starts, `following_window_size` relays
  `SIGWINCH` during the relay); the scripted shell stays unsized (`0 0`,
  which programs read as 80 columns) so its transcripts are reproducible.
  The interactive shell also records the columns and where in the
  transcript they changed (`ShellResult.window_columns`, an attribute
  and not a dataclass field, so equality, `asdict` and
  `dataclasses.replace` leave it out and a host's changed transcript is
  read without them; `with_window_columns` attaches them, copy and
  pickle keep them).
  POSIX
  terminal modules are imported at use sites. `posix_terminal_available()`
  answers "can shell steps run here?" with `importlib.util.find_spec`, i.e.
  without importing `pty`/`termios` (it runs on every host invocation via
  the help text); shell entry points raise a WSL hint when it is false,
  while catalog, question and editor paths work on Windows. Tests simulate
  Windows by setting those modules to `None` in `sys.modules` (shell) or by
  monkeypatching the predicate in the importing module (run, cli) — there
  is no `sys.platform` check anywhere.
- `run.py` — `TutorialRunner`, `RunResult`. Transcript checks replay the
  terminal (`apply_line_editing` over `TerminalRows`): without a width
  as one line per newline, as always; with the widths that
  `recorded_text` puts into the text as marks, as rows with soft wraps,
  so a command typed past the margin is read as bash received it
  (`run.nw`, "Replaying the terminal's rows"; the alternate screen of a
  full-screen program is still read line by line). The tests read
  recordings of a real bash (`TYPED_VISITS`, with the keys typed);
  `PYTORIAL_RECORD_TYPED_VISITS=file` records them all again
  (`run.nw`, "Reading what a learner typed"). Orchestrates one tutorial:
  iterates steps, invokes the shell/editor/select/input handler for each
  `step_kind`, gates author-supplied `pre_command` / `check_command` /
  `post_command` behind `--allow-shell`, and writes transcripts via the
  state store. Standalone `tutorial run` defaults that flag off, while
  embedded CLI helpers default it on for trusted bundled tutorials.
  `require_runnable_here` runs before `select_run` (the only place a run
  is created) and refuses, with the WSL hint, a tutorial that has shell
  steps (for the PTY-backed backends) or hooks that would execute when no
  POSIX terminal is available — so no run or workspace is left behind.
  It is a thin layer over the non-raising `reasons_not_runnable_here`;
  `TutorialRunner.cannot_run_here` asks the same question for `list`,
  which then shows `needs WSL` instead of the progress status (three
  tab-separated fields either way; unchanged on POSIX).
  `workspace_for_run` / `current_run` implement per-directory runs for
  `workspace: cwd` tutorials (resume, `list`, `progress` are scoped to
  the cwd; `review` is not).
- `cli.py` — Typer app exposing `tutorial list / run / review / install`,
  plus `create_app`, `add_typer_subcommand`, `add_argparse_subcommand` so
  the CLI can be embedded as a subcommand inside another Typer or
  argparse application. The console script is `pytorial` with `tutorial`
  kept as an alias; the embedded subcommand default name stays
  `tutorial`. User-facing command examples (README, lessons, CLI
  messages) use the `tutorial` alias, because that spelling is the same
  standalone and embedded. The one message that spells out a command to
  type, the run summary, instead names the command as mounted:
  `emit_run_summary(result, command=...)` gets `parser.prog` from the
  argparse front end and `ctx.parent.command_path`
  (`tutorial_command_path`) from Typer, so a host's learner reads
  `myhost tutorial review <id>`. `make_console` builds every console with Rich
  markup off, so interpolated paths and titles containing `[` print
  literally; style with `style=`, never with markup tags. Layout
  decisions (the `list` table versus tab-separated rows) ask
  `stream_is_a_terminal(console.file)`, never `console.is_terminal`,
  which `FORCE_COLOR` turns true for captured output; `test_cli.py` has an
  autouse fixture that clears `FORCE_COLOR`/`NO_COLOR`/`TTY_COMPATIBLE`.
  The
  standalone-only `develop` command bypasses the state store; it runs a
  step of a `workspace: cwd` tutorial in the cwd (via `workspace_for_run`)
  but always keeps the step source it edits (`step.md`) in a separate
  temporary scratch directory.

Embedded hosts (`add_typer_subcommand` / `add_argparse_subcommand`)
prepend the `using-tutorials` lesson before host-specific tutorials, do
not load the user's installed tutorial directory, and hide the
standalone-only `install` command. The subcommand is registered on every
platform so hosts need no platform logic; `with_platform_note` appends
the WSL pointer to the group and `run` help where shell steps cannot run.

## Tutorial format (authoring)

A tutorial is a single Markdown file with YAML front matter
(`id`, `title`, `summary` required; optional `workspace: fresh|cwd`,
where `cwd` runs the steps in the directory the reader launched from and
scopes run selection, `list`, and `progress` to that directory). Each
top-level `# Heading` becomes one step. A step may begin with a fenced
```` ```tutorial-step ```` YAML
block; recognised fields are `required_patterns`, `pre_command`,
`check_command`, `post_command`, `hint`, `edit_file`, `kind`, `options`,
`answers`. `pre_command` / `check_command` / `post_command` only execute
when the reader passes `--allow-shell`. Use YAML `|` (not `>`) for
multi-line shell so newlines survive into one bash process.

Built-in tutorials: `using-tutorials`, `shell-basics`, `writing-tutorials`.
`using-tutorials` is the universal lesson that embedded hosts mount
alone, so it must stay self-contained: it may name no other tutorial id
and no standalone-only verb (`install` is taught at the end of
`writing-tutorials` instead), and it must never run or restart itself
from a step (a nested `--restart` becomes the latest run and breaks its
own `review` steps). `test_universal_tutorial_depends_on_nothing_a_host_lacks`
(`catalog.nw`) and
`test_universal_tutorial_first_step_passes_on_an_embedded_listing`
(`cli.nw`) enforce the first part.
Repo-local example: `tutorials/shell-basics.md`.

## Conventions

- Python ≥ 3.10 (uses `from __future__ import annotations`, `X | Y` types,
  PEP 604 unions). Poetry-managed; runtime deps are `platformdirs`,
  `PyYAML`, `rich`, `typer`.
- Heavy dependencies are imported **at the point of use**, not at module
  level: `rich`, `yaml`, `urllib.request`, `platformdirs`, `argparse`,
  `tempfile`, `csv`, `json`, `hashlib`. Hosts embed the CLI as a
  subcommand, so `import pytorial` runs on every invocation of the host,
  and these are only needed once a tutorial command actually does
  something. Each one has a named chunk (`<<import the YAML parser>>`)
  referenced from the function bodies that use it; where only one branch
  needs it, the reference goes inside that branch. Names used solely in
  annotations (`Console`, `argparse`) go in a `TYPE_CHECKING` block, which
  is safe because `from __future__ import annotations` leaves annotations
  unevaluated — but it means `typing.get_type_hints()` on those functions
  would raise `NameError`, so Typer command callbacks must keep to
  `Annotated` and standard-library annotations. `tests/unit/test_import_cost.py`
  (from `<<test [[import_cost.py]]>>` in `pytorial.nw`) enforces all of
  this by probing a fresh subprocess.
- A test fixture that two chapters need is defined once, in the lower
  layer's chapter, and imported by the other test file through a
  `<<borrowed test fixtures>>` chunk (`test_cli.py` takes
  `write_in_place_tutorial` from `test_run.py`). This relies on pytest's
  default `prepend` import mode and on `tests/unit/` having no
  `__init__.py`. Same-named helpers that differ per chapter on purpose
  (`write_demo_tutorial`, `no_posix_terminal`) stay separate.
- Packaging: the modules and lesson `.md` files are generated and
  git-ignored, so `pyproject.toml` must include them explicitly. In
  Poetry an `include` beats an `exclude`, and an `exclude` cannot be
  limited to one format; so lessons are included **by name** (a new
  built-in lesson needs a line there as well as in
  `BUILTIN_TUTORIAL_FILES`), and the `.nw` sources are excluded globally
  and re-included for the sdist only. The sdist is also rebuildable with
  `make`: it carries every `Makefile`, the inputs of `doc/`, and the
  *tracked, non-hidden* files of the `makefiles/` submodule, matched by
  patterns because Poetry does not see a submodule's ignore rules (that
  directory collects ignored build products). A new tracked file type in
  the submodule, or a new input of `doc/Makefile`, needs a line in
  `pyproject.toml`. `tests/unit/test_packaging.py` (from
  `<<test [[packaging.py]]>>` in `pytorial.nw`) opens the built wheel and
  sdist and compares their contents with the source tree; it needs
  `make compile` to have run, which `make test` ensures.
- Black target version is `py310`.
- Bumping the package version: edit `version` in `pyproject.toml`; the
  top-level `Makefile` reads it for `gh release create`.
- `make publish` runs `poetry publish` and `gh release create` against
  the version string from `pyproject.toml`.
