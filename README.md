# CrossExamine AI

**One prompt. Multiple AI models. A blind cross-audit and a judged final answer.**

CrossExamine AI is a Chrome extension that sends one prompt to ChatGPT, Claude and Gemini, has the models critique each other's answers without knowing who wrote them, and asks a model of your choice to act as Judge.

[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/crossexamine-ai/phijfhgjhdhaopgaeofnbeaolkaombnc) <!-- VERIFY: replace with your store link -->

---

## Why I built it

For questions that mattered, I used to ask ChatGPT, Claude and Gemini the same thing, one tab at a time. The answers were rarely the same, and the differences between them were often as valuable as the answers themselves.

While learning system design, I compared SOAP and REST APIs. Only one model raised transaction handling and ACID compliance as a consideration. When I showed that point to another model, it agreed it had missed it.

Getting that second opinion meant copying answers between tabs by hand. CrossExamine AI turns that manual routine into one structured workflow.

## How it works

| Stage | What happens |
|---|---|
| **1. Broadcast** | You type your prompt once. It is sent to two or three models of your choice. |
| **2. Blind Cross Audit** | Each model receives the other models' answers, with model names hidden and the order shuffled, and critiques them against its own answer. |
| **3. Judge** | A model you choose ranks the original answers and combines the strongest points into one final answer, using the audits. |

## Key features

- **Any two or all three models.** Use whichever AI services you already have.
- **No API keys.** It works with your existing ChatGPT, Claude and Gemini web accounts.
- **Blind audits.** Model names are hidden and the order is shuffled to reduce brand bias.
- **You choose the Judge** from the participating models.
- **Lean Judge prompt.** The Judge reuses the conversation it already has, so the prompt stays within input limits.
- **Side panel interface.** Everything runs from one panel next to your tabs.

## How to use it

1. Install the extension and sign in to at least two of: ChatGPT, Claude, Gemini.
2. Click the CrossExamine AI icon to open the side panel.
3. Choose your models, type your prompt and click **Broadcast**.
4. When all answers have finished, click **Run Blind Cross Audit**.
5. When the audits have finished, choose a Judge and click **Deliver Judge Verdict**. The Judge's tab opens with the final answer.

## Screenshots

<!-- Add 2 to 3 screenshots or a short GIF. Check that no personal chats, account names or other tabs are visible. -->
| Side panel | Judge verdict |
|---|---|
| ![Side panel](screenshots/side-panel.png) | ![Judge verdict](screenshots/judge-verdict.png) |

## Product documentation

This repository contains the product thinking behind CrossExamine AI:

| Document | What it covers |
|---|---|
| [Product Requirements (PRD / FRD)](docs/PRD.md) | Problem, users, requirements, acceptance criteria, metrics |
| [Product Decisions](docs/PRODUCT_DECISIONS.md) | Key trade-offs and why each choice was made |
| [Architecture](docs/ARCHITECTURE.md) | High-level design and how the three stages work |
| [Testing and Limitations](docs/TESTING.md) | Test strategy, test matrix and known limitations |
| [Changelog](CHANGELOG.md) | Release history |

## Privacy

- The extension reads page content only in your ChatGPT, Claude and Gemini tabs, and only when you run a stage.
- It does not send your prompts or answers to any server of its own. Text moves only between your open AI tabs.
- It does not collect analytics or personal data.

See [PRIVACY.md](PRIVACY.md) for the full policy. <!-- VERIFY: matches your final code and your existing privacy file -->

## Known limitations

- It works by reading the AI websites. When a site changes its layout, a part of the workflow can break until it is updated.
- You need to be signed in to each model you select.
- Very long answers are shortened before being passed to other models, to stay within input limits.
- With only two models, each auditor can usually guess who wrote the other answer, so hidden names reduce bias but do not remove it.
- The Judge is also a model. Its verdict is a well-structured second opinion, not a guaranteed truth.

## Roadmap

- Optional API mode for users who prefer reliability over using their existing subscriptions
- Selector settings that can be updated without a new store release
- Export of the full council (answers, audits and verdict) as a report
- Support for more AI services

## About

Built by Mridul Tripathi. Feedback and ideas are welcome through GitHub Issues.

<!-- VERIFY: choose a license. For docs-only, "Documentation © 2026 Mridul Tripathi. All rights reserved." is enough. -->
