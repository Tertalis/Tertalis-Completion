# AI agent entry point — Tertalis Completion

## Current development routing (independent of this source revision)

`main` is the world-facing snapshot, not the default development branch.
You are not authorized to modify the `main` branch unless the user
explicitly authorizes that operation.
The default development branch is `integration`.
The sole shared coordination authority is [Tertalis/AI-Workflow@integration](https://github.com/Tertalis/AI-Workflow/tree/integration/ai-workflow).
Read its current index and protocol explicitly before acting; obey its current
cutover status. Local historical coordination records and old freeze/routing
instructions are not operational authority. The remaining setup and source
instructions below describe this checkout, not the latest development revision.

This repository is the prospective Completion application workstream
and an imported snapshot of the Tertalis platform. There is not yet an
implemented Completion AppPack, VS Code extension or application launcher.
Do not present it as runnable end-user completion software.

## Orientation and ownership

1. Read [README.md](README.md) and [SETUP.md](SETUP.md).
2. Read the canonical
   [coordination index](https://github.com/Tertalis/AI-Workflow/blob/integration/ai-workflow/index.txt)
   and
   [protocol](https://github.com/Tertalis/AI-Workflow/blob/integration/ai-workflow/coordination-protocol.txt).
3. On that canonical `Tertalis/AI-Workflow` `integration` ref, review
   `ai-workflow/handoff/completion-thread.txt`,
   `ai-workflow/state/completion.txt`, current assignments and inbox,
   before acquiring any ownership claim.
4. Read relevant `docs/` and `design/` contracts for application
   lifecycles, externally initiated work, LLM execution, cancellation
   and shared host boundaries. Historic draft designs are not a
   substitute for current verified implementation behavior.

## Required boundaries

- This repository's `ai-workflow/` directory is an inherited
  historical copy, NOT a separately authoritative coordination inbox.
  The new repository does not create a new Coordinator.
- The Completion workstream owns Completion-specific application logic
  and the VS Code extension. It does not own the shared platform
  `backend/` or reusable first-party Packs.
- Completion must not independently launch or own a competing shared
  inference authority. Route reusable runtime/provider/resource gaps
  through the canonical Integration coordination process.
- Distinguish VS Code observations from platform application operations:
  unsaved editor content is supplied by the extension, and source files
  are data, not CodeEntries just because they contain code.
- Adopt new platform revisions only through authorized verified
  integration; failed adoption leaves the old pinned revision intact.
- Preserve history and accepted evidence. No destructive branch
  actions, force pushes or unapproved failure tests.

## Setup and verification

From the repository root on Windows:

```powershell
.\setup.bat
.\python-embedded\python.exe -X frozen_modules=off -m pytest tests
```

These are platform setup and test commands, not application launch
commands. No Completion application-specific setup or `run.bat` exists
at present. Report exact refs, checks actually performed and any
unverified assumptions. Follow the canonical handoff/finish barrier.
