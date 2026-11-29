# CrossExamine AI: Product Requirements (PRD / FRD)

| | |
|---|---|
| **Product** | CrossExamine AI (Chrome extension) |
| **Owner** | Mridul Tripathi |
| **Status** | Live on the Chrome Web Store |
| **Last updated** | November 2026 |

---

## 1. Problem statement

People who use more than one AI assistant often get different answers to the same question. Those differences are valuable: one model catches an edge case another misses, or one model's answer exposes another's error.

Today, getting that value is manual. The user has to:
1. Paste the same prompt into each AI website.
2. Wait for each answer.
3. Copy answers between tabs to ask each model what the others got right or wrong.
4. Combine everything into a final view themselves.

This takes several minutes per question and is error-prone, so most people skip it and rely on a single model.

## 2. Goals and non-goals

**Goals**
- Let a user get multiple models' answers, a structured critique of each, and a combined verdict from one place.
- Work with the AI accounts users already have, with no API keys or setup.
- Reduce brand bias when models critique each other.
- Keep the workflow reliable on live websites that the product does not control.

**Non-goals**
- Building a new AI model or chatbot.
- Guaranteeing that the final answer is correct. The product provides more perspectives, not certainty.
- Fully autonomous agents. The user stays in control and moves through each stage.
- Storing or syncing conversations on a server.

## 3. Target users

| Persona | Need |
|---|---|
| **The careful researcher** (students, analysts) | Wants to check facts and catch gaps before relying on an answer |
| **The decision maker** (professionals, founders) | Wants a balanced view on important questions, not one model's opinion |
| **The learner** | Wants to see how different models explain the same concept |
| **The AI power user** | Already uses several models and wants to compare them faster |

**Assumption:** the user is signed in to at least two of ChatGPT, Claude and Gemini in Chrome.

## 4. User journey

1. User opens the side panel and selects two or three models.
2. User types a prompt and clicks **Broadcast**. The prompt is sent to each selected model.
3. User waits until each model has finished answering.
4. User clicks **Run Blind Cross Audit**. Each model receives the others' answers, without names, and critiques them.
5. User waits for the audits to finish.
6. User chooses a Judge and clicks **Deliver Judge Verdict**. The Judge's tab opens with a ranking and a combined final answer.

## 5. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| **Setup and selection** | | |
| FR-01 | The user can open the extension as a Chrome side panel. | Must |
| FR-02 | The user can select any two of ChatGPT, Claude and Gemini, or all three. | Must |
| FR-03 | The workflow cannot start with fewer than two models selected. | Must |
| FR-04 | The user can choose to start each model in a new chat. If a model's tab is closed, it is opened automatically. | Should |
| **Stage 1: Broadcast** | | |
| FR-05 | The user enters a prompt once, and it is sent to every selected model. | Must |
| FR-06 | The extension waits until each site is ready before sending. | Must |
| FR-07 | The extension reports "sent" only when the site has accepted the prompt, and reports a clear failure otherwise. | Must |
| FR-08 | The panel shows the status of each model separately. | Must |
| **Stage 2: Blind Cross Audit** | | |
| FR-09 | The extension reads each model's latest answer only after it has finished generating. | Must |
| FR-10 | It reads only the answer to the latest prompt, never an older answer in the same chat. | Must |
| FR-11 | It ignores hidden labels, buttons and error banners when capturing an answer. | Must |
| FR-12 | Each model receives the other models' answers with model names removed and the order shuffled. | Must |
| FR-13 | The audit prompt asks the model to identify strengths, errors and omissions, and not simply agree. | Must |
| FR-14 | Very long answers are shortened before sharing, and the recipient is told the text was shortened. | Should |
| **Stage 3: Judge** | | |
| FR-15 | The user chooses the Judge from the participating models only. | Must |
| FR-16 | Stage 3 runs only after Stage 2 has completed for all participants. | Must |
| FR-17 | The Judge prompt reuses the Judge's existing conversation (its own answer and audit) instead of repeating them. | Must |
| FR-18 | The Judge prompt includes the other models' complete audits, with a mapping from shuffled labels to model names. | Must |
| FR-19 | The Judge ranks the original answers and produces one combined answer, flagging unresolved uncertainty. | Must |
| FR-20 | After sending, the extension switches to the Judge's tab. | Should |

## 6. Non-functional requirements

| Area | Requirement |
|---|---|
| **Privacy** | No prompts, answers or personal data are sent to any server operated by the extension. No analytics. |
| **Permissions** | Request only the permissions needed: side panel, scripting, tabs, and access to the three AI websites. |
| **Reliability** | Failures are reported per model with a clear reason, never silently reported as success. |
| **Resilience** | Answer detection uses more than one method, so a single layout change does not break the workflow. |
| **Responsiveness** | Stages run for all models in parallel. The panel shows progress while waiting. |
| **Store compliance** | No remotely loaded code (Chrome Manifest V3). |

## 7. Acceptance criteria

**Stage 1**
- *Given* two or three models are selected and signed in, *when* the user clicks Broadcast, *then* each model receives the prompt once and the panel shows "Sent" for each.
- *Given* a site shows an error after sending, *when* the extension detects it, *then* the panel shows a failure for that model, not "Sent".

**Stage 2**
- *Given* all selected models have finished answering, *when* the user runs the audit, *then* the panel shows a word count for each captured answer, and each model receives the other answers without model names.
- *Given* a model has not finished answering, *when* the user runs the audit, *then* the extension waits or reports that the answer is not ready. It never sends an empty or partial answer.

**Stage 3**
- *Given* Stage 2 has completed, *when* the user delivers the verdict, *then* the Judge receives the other models' full audits and the label mapping, and the Judge's tab opens.
- *Given* Stage 2 has not completed, *when* the user clicks Deliver Judge Verdict, *then* the extension explains what is missing and does not send.

## 8. Edge cases

| Case | Expected behaviour |
|---|---|
| User is not signed in to a selected model | Clear failure for that model ("chat box not found, are you signed in?") |
| Several tabs open for the same model | Use the tab that holds the current prompt |
| A model is still generating | Wait for it to finish, with a time limit |
| Site shows a temporary error | Report it, or retry where safe, without sending the prompt twice |
| Answer is very long | Shorten it before sharing, and say so |
| Another browser extension changes the AI site's layout | Detection may fail; report clearly and document as a known limitation |
| Only two models selected | Workflow runs; note that each auditor can guess the other model |

## 9. Success metrics

*These define how success would be measured. They are not yet tracked.*

| Metric | Definition |
|---|---|
| **Activation** | Share of installs that complete Stage 1 at least once |
| **Workflow completion** | Share of Stage 1 runs that reach a Judge verdict |
| **Stage success rate** | Share of stage runs with no model failure |
| **Retention** | Share of users who run a council again within 7 days |
| **Store rating** | Average Chrome Web Store rating and review count |

## 10. Constraints and assumptions

- The extension depends on the layouts of three websites it does not control.
- Each site sets its own limits on message length and usage.
- Users must have active accounts with the models they select.
- Model behaviour (for example, a tendency to agree) affects audit quality.

## 11. Out of scope for this version

- API-based connections to the models
- Saving or exporting council results
- Models other than ChatGPT, Claude and Gemini
- Automatically running all three stages without user clicks

## 12. Open questions

- Should a future version offer an API mode alongside the browser mode?
- How should the product measure whether a Judge verdict is actually better than a single answer?
- Should users be able to edit the audit and Judge instructions?
