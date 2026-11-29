# CrossExamine AI: Architecture

A high-level view of how the extension works. Site-specific details (such as page selectors) are intentionally left out, because they change often.

---

## 1. Overview

CrossExamine AI is a browser-side orchestration tool. It has no backend server. It coordinates three AI websites that the user already has open and signed in to.

```mermaid
flowchart TB
    U[User] --> SP[Side panel<br/>prompt, model selection, Judge choice, status]
    SP --> ORC[Orchestrator<br/>stages, tab tracking, prompt building]
    ORC --> H1[Site helper<br/>ChatGPT tab]
    ORC --> H2[Site helper<br/>Claude tab]
    ORC --> H3[Site helper<br/>Gemini tab]
```

## 2. Components

| Component | Responsibility |
|---|---|
| **Side panel** (`sidepanel.html`, `sidepanel.js`) | User interface, model and Judge selection, per-model status, and the orchestration of the three stages |
| **Site helpers** (`page-helpers.js`) | Injected into each AI tab when a stage runs. Types and sends prompts, confirms they were accepted, waits for answers to finish, and reads them |
| **Background service worker** (`background.js`) | Opens the side panel when the extension icon is clicked |
| **Manifest** (`manifest.json`) | Permissions and configuration |

<!-- VERIFY: update this table if your final version split responsibilities differently. -->

**Why this split.** The side panel decides *what* happens. The site helpers handle *how* to do it on each website. When a website changes, only the helper logic needs to change.

## 3. How the three stages flow

```mermaid
sequenceDiagram
    actor User
    participant Panel as Side panel
    participant A as Model A tab
    participant B as Model B tab
    participant J as Judge tab (one of the participants)

    User->>Panel: Prompt + selected models
    Panel->>A: Stage 1: send prompt
    Panel->>B: Stage 1: send prompt
    A-->>Panel: Confirm accepted
    B-->>Panel: Confirm accepted

    User->>Panel: Run Blind Cross Audit
    Panel->>A: Read finished answer
    Panel->>B: Read finished answer
    Panel->>A: Stage 2: B's answer, name hidden, critique it
    Panel->>B: Stage 2: A's answer, name hidden, critique it

    User->>Panel: Deliver Judge Verdict (choose Judge)
    Panel->>A: Read audit
    Panel->>B: Read audit
    Panel->>J: Stage 3: other models' audits + label mapping
    J-->>User: Ranking and combined answer
```

## 4. State the extension keeps during a session

- Which models are taking part
- Which browser tab belongs to each model
- The last prompt sent to each model, used to find the right answer on the page
- The captured original answers
- The shuffled label order shown to each auditor, used for the Judge's label mapping

All of this stays in the browser session. Nothing is stored on a server.

## 5. Reliability mechanisms

The extension depends on websites it does not control, so it is built to detect problems rather than assume success.

| Risk | How it is handled |
|---|---|
| Site not ready when the prompt is sent | Wait until the chat box exists, then allow extra time after a page load |
| Prompt typed but not sent | Confirm the site accepted it before reporting "sent" |
| Temporary site error | Detect the error and report it, without sending the prompt twice |
| Answer still being written | Wait until generation stops and the text stops changing, with a time limit |
| Reading an old answer | Only accept an answer that appears after the latest prompt |
| Hidden labels or buttons captured as the answer | Filter out screen-reader labels, button text and error banners |
| Site layout changed | Use more than one way to find answers, and report clear diagnostics when all fail |
| Message too long for the site | Shorten very long answers, and keep the Judge prompt lean by reusing context |
| Several tabs for the same model | Use the tab that holds the current prompt |

<!-- VERIFY: keep only the rows your final version actually implements. -->

## 6. Permissions

| Permission | Why it is needed |
|---|---|
| `sidePanel` | Show the extension in Chrome's side panel |
| `scripting` | Run the site helpers inside the AI tabs |
| `tabs` | Find, open and switch to the AI tabs |
| Access to chatgpt.com, claude.ai, gemini.google.com | Read and write in those three sites only |

## 7. Main trade-off: websites versus APIs

| | Websites (current) | APIs (possible future mode) |
|---|---|---|
| Setup for users | None | API keys for each provider |
| Cost for users | Uses existing accounts | Pay per use |
| Reliability | Can break when a site changes | Stable |
| Maintenance | Ongoing updates to site logic | Low |

## 8. Future improvements

- Keep site selectors in a settings file that can be updated without a new store release. This would contain data only, never code, to comply with Chrome Web Store rules.
- An optional API mode.
- Automated checks that warn when a site's layout changes.
