# 15.431 Exam Toolkit

A study and exam aid for MIT 15.431 Entrepreneurial Finance. Everything runs in the browser from a single file (`index.html`). The calculators, answer bank and breakdown work offline; the optional live AI answer needs internet and your own Anthropic API key.

**Live site:** https://jessjlin013.github.io/15.4311toolkit/

## What's inside

- **Exam plan:** No-AI mode switch, per-question workflow, time budget and exam timer, Google search links that skip AI Overviews (udm=14), sources to bookmark, and a night-before checklist.
- **Calculators**, each showing its work and running automatic checks:
  - priced round with option pool shuffle, grant-to-target-%, quick dilution
  - SAFE/note conversion (cap vs discount), VC method, scenario MOIC/IRR
  - anti-dilution (none, full ratchet, weighted average), staging and implied probabilities, LTV/CAC
- **Break down a question:** paste a question and the closest answer-bank matches appear first, followed by an optional **Answer with AI** button (Claude interprets and solves the new question live, with web search, using your own Anthropic API key) and then the course topics, steps, ambiguities and traps.
- **Self-check:** a checklist of common mistakes by topic.
- **Answer bank:** 146 questions with reasoned answers: every question from the four practice exams (2023, practice final, 2024, 2025) plus predicted questions. Searchable and filterable by exam.
- **Payoff diagram:** convertible vs participating (capped) preferred, with breakpoints and the crossover exit value.
- **Formulas:** the course formula sheet.

## Use offline

Download `index.html` and open it in Chrome, Safari or Edge. Inputs are saved in that browser.

## Live AI answers (optional)

Open **Break down a question → AI settings**, paste an Anthropic API key from https://platform.claude.com/settings/keys, and press **Answer with AI**. The key is stored only in your browser's local storage – it is never in this repo. Each answer costs a few cents of API usage. Check your exam's AI policy before using it.
