# BrizzBill web app — instructions for Claude Code

This repository will hold the BrizzBill web app. The full design and build kit is in `kit/` as two zip files.

## First session only

1. Unzip both kit files into `kit/` (same folder), then delete the zips from the working tree:
   `cd kit && unzip -o brizzbill-webapp-kit-1-core.zip && unzip -o brizzbill-webapp-kit-2-states.zip`
   The kit ends up in `kit/brizzbill-webapp-kit/`.
2. Read, in full: `kit/brizzbill-webapp-kit/START-HERE.md`, `BUILD.md`, `PORTING.md`, `DATA.md`, `DEPLOY.md`, `README.md`.
3. Commit the unzipped kit so later sessions have it.

## Every session

- Follow `kit/brizzbill-webapp-kit/BUILD.md`. The stack and rules in §2–4 are fixed — ask before changing them.
- The UI must be **identical** to the prototypes in `kit/brizzbill-webapp-kit/prototypes/`. Port each screen from its desktop and mobile prototype as `PORTING.md` explains. Never redesign from a screenshot; never skip, merge or simplify a screen, tab, button, field, dialog or state.
- After each screen: tick its items in `kit/brizzbill-webapp-kit/INVENTORY.md` (commit the ticked file) and run `node kit/brizzbill-webapp-kit/tools/visual-check.mjs <route>`. Report which items are done and the visual-check result. A screen with open items is not done.
- Work phase by phase (`BUILD.md` §5). Commit small, with clear messages, on the session branch.
- The app is deployed at https://brizzbill.avxmaker.com (see `DEPLOY.md`). Never commit `.env` or real keys; keep `.env.example` up to date.
