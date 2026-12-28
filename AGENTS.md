<!-- hexiel:index -->
# Project instructions (index)

Instructions are split into small topic files in `.hexiel/instructions/`. Read a topic with the `read` tool before doing work it covers; the ones matching your request are attached automatically.

## Core: Testing (required)
## Testing (required)

- Every change adds or updates unit tests at minimum. A bug fix gets a regression test that fails
  without the fix.
- Run the relevant unit tests, then the project's full test, lint and format gate. Do not say a task
  is complete until the tests pass. If a gate cannot be run, say so explicitly and name the gap.
- Never delete, skip or weaken a test or check to get green. Fix the cause.

## Topics
- `.hexiel/instructions/agents-edited-6bb04a-code-style.md` — Code style
- `.hexiel/instructions/agents-edited-6bb04a-project-structure.md` — Project structure
- `.hexiel/instructions/defaults-coding-rules-nasa-power-of-10.md` — Coding rules (NASA Power of 10)
- `.hexiel/instructions/defaults-documentation-comments.md` — Documentation comments
- `.hexiel/instructions/defaults-research-and-reference-docs.md` — Research and reference docs
- `.hexiel/instructions/defaults-testing-required.md` — Testing (required)
- `.hexiel/instructions/defaults-understand-before-editing.md` — Understand before editing


# Arkanoid Project Rules

## Directory Structure
- All scripts must be placed under `Assets/Code/` or its subdirectories
- Organize by purpose:
  - `Core/` — game entry point, GameManager, state management
  - `Player/` — paddle, player input
  - `Gameplay/` — ball, bricks, game logic
  - `UI/` — HUD, menus, interface
  - `Audio/` — sound effects, music
  - `Utils/` — shared utilities, extensions
- Place new scripts in the appropriate directory by purpose
- If no suitable directory exists for a new feature, create a new subdirectory under `Assets/Code/`
- Do not place scripts directly in `Assets/` (unless explicitly required)

## Code Style
- Class names: PascalCase
- Method names: PascalCase
- Private field names: _camelCase
- Every script must include a short comment describing its purpose

## Prohibited Actions
- Do not use FindObjectOfType; use Inspector references instead
- Do not create new packages
