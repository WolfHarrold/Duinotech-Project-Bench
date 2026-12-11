# AGENTS.md: Duinotech Project Bench

This file tells AI coding agents (Claude Code, Codex, Cursor, Copilot, Gemini CLI and others) how to work on this repo. People read README.md. Format: https://agents.md

## Project Overview

23 builds for the Duinotech XC3900 UNO Learning Kit. Each build is an STE task sheet (connect, upload, test, fault isolation) with cautions, tick boxes and copy-ready Arduino code. Live page: https://wolfharrold.github.io/Duinotech-Project-Bench/

## Files

- `index.html`: the full page. Ticks save in the browser (localStorage).

## Build And Test

- There is no build step and no test suite.
- Open each page in a browser. Check it at phone width (390 px) and desktop width (1280 px).
- Open the browser console. Make sure that there are no errors.
- Tick a step, then reload the page. Make sure that the tick stays.
- If you change a sketch and `arduino-cli` is installed, compile it: `arduino-cli compile --fqbn arduino:avr:uno <sketch-folder>`.

## Repo Rules

- Use only the parts in the XC3900 kit. If a build needs another part, say so in its parts list.
- All builds use the same home pins, so the parts can stay connected. Do not move a pin unless you check every build.
- The LED matrix (MAX7219) uses DIN to D12, CLK to D11 and CS to D10.
- Buttons use `INPUT_PULLUP`. Do not add pull-down resistors.
- For LEDs, 220 Ω or 470 Ω resistors both work. Davi has 470 Ω.
- Write steps in ASD-STE100 Strict mode: one instruction in each step, the caution before its step and 20 words or fewer in each sentence.

## Rules For Every Agent

- **Owner:** Davi (Wolf Harrold). He is a beginner coder. After each change, explain what you did in short, plain steps.
- **Writing:** Write replies and page text in short, plain ASD-STE100 style (ASD-100). Use Australian spelling and English only. Use Title Case for titles.
- **Access:** Meet WCAG 2.1 AA (HCD-100). Make each page work on a phone first. Keep text contrast at 4.5:1 or more and touch targets at 44 px or more. Keep a visible keyboard focus. Stop animation when the device asks for reduced motion.
- **Facts:** Do not invent facts. If a fact is missing, ask Davi. On a public page, link each fact to its source.
- **Secrets:** Never write an API key, password or token in a file or a commit.
- **Privacy:** Keep home and work separate. Put no Employment Plus data and no personal details in this repo. In screenshots, hide names, emails, IDs and exact times.
- **Scope:** Change only what the task needs. Ask Davi before you delete a file, add a dependency or rename the repo.
- **Commands:** You can run the commands in "Build And Test". Do not run deploy commands.

## Commits And Pull Requests

- Work on a new branch. Open a pull request. Davi reviews and merges it.
- Write a short commit message that says what changed and why.
- Do the checks in "Build And Test" before you commit.

## About This File

- This file is the master set of agent rules for this repo. If a CLAUDE.md file exists, it only imports this file.
- When a rule changes, update this file in the same pull request.
- If a sub-folder needs different rules, add an AGENTS.md file in that folder. The nearest file wins.
