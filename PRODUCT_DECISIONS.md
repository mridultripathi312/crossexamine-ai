# CrossExamine AI: Product Decisions

This document records the main product decisions, the options considered and the trade-offs accepted.

---

## 1. Use the AI websites, not their APIs

**Context.** The extension needs to send prompts to three models and read their answers.

**Options**
- **APIs:** reliable and stable, but users need API keys and pay per use, separately from any subscription they already have.
- **The websites:** works with the accounts users already have, with no setup or extra cost, but depends on website layouts that can change.

**Decision.** Use the websites.

**Why.** The target user already pays for or uses these services. Asking them to create API keys and pay again would stop most people from trying the product.

**Trade-off accepted.** The extension can break when a site changes its layout. This is reduced with fallback detection and clear error reporting, and documented as a known limitation. An API mode is on the roadmap.

---

## 2. Support any two models, not only all three

**Context.** The first version required all three models.

**Problem.** Many people use or pay for only one or two of these services. Requiring all three blocked them completely: one missing model stopped the whole workflow.

**Decision.** Allow any two models or all three, with a minimum of two.

**Why two is the minimum.** A cross-audit needs at least one other perspective. With one model there is nothing to compare.

**Trade-off accepted.** With two models, each auditor can usually guess who wrote the other answer, so hidden names reduce bias less.

---

## 3. Hide model names and shuffle the order in audits

**Context.** Models may judge answers differently when they know which company produced them.

**Decision.** Remove model and company names from shared answers and shuffle their order for each auditor.

**Trade-off accepted.** This reduces bias but does not remove it. Writing style can still reveal the author, especially with two models.

---

## 4. Tell auditors not to simply agree

**Context.** In testing, models often approved each other's answers with little real critique.

**Decision.** The audit prompt asks each model to identify where the other answers are stronger, where they fall short (including errors in its own answer), and to say plainly if something is wrong.

**Why.** The value of the product comes from disagreement and gaps, not from polite agreement.

---

## 5. Let the user choose the Judge, from participants only

**Decision.** The user picks the Judge, and only from the models that took part.

**Why.** The Judge already has the original question, its own answer and its own audit in its conversation. A model that did not take part would lack that context. Letting the user choose also respects personal preference.

**Trade-off accepted.** The Judge may favour its own answer. The Judge prompt asks for a ranking with reasons, which makes any bias easier to spot.

---

## 6. Keep the Judge prompt lean by reusing context

**Context.** An early version repeated every original answer inside the Stage 2 and Stage 3 prompts. The Judge prompt grew too long and failed on Gemini's input limit.

**Options**
- Keep sending everything: complete but long, and likely to fail.
- Summarise the answers and audits: shorter, but loses detail and adds a risk of errors.
- **Reuse the Judge's own conversation** and send only what it has not seen.

**Decision.** Reuse context. The Judge prompt includes the other models' complete audits and a mapping from shuffled labels to model names, but not the answers and audit the Judge already has.

**Why.** This removes repetition without losing any information. It is context engineering: deciding what the model needs to receive, not just how to word the instruction.

---

## 7. Move through stages manually

**Decision.** The user clicks to start each stage rather than running all three automatically.

**Why.** Models take different and unpredictable amounts of time to answer. Manual stages let the user check the answers before the audit and stay in control. It also made each stage easier to test and debug.

**Trade-off accepted.** More clicks. Automatic progression is a possible future option.

---

## 8. Report failures honestly, per model

**Context.** An early version reported "sent" as soon as it had typed the prompt, even when the site rejected it. The failure only appeared later, in Stage 2.

**Decision.** Report success only after confirming the site accepted the prompt, and show the status and failure reason for each model separately.

**Why.** A false success report is worse than a clear failure, because the user cannot tell what went wrong.

---

## 9. Shorten very long answers before sharing

**Decision.** Answers above a length limit are shortened before being passed to other models, with a note that the text was shortened.

**Why.** Each site limits how much text one message can hold. Shortening keeps the workflow running instead of failing.

**Trade-off accepted.** An auditor may miss content from the end of a very long answer.
<!-- VERIFY: confirm the length limit used in your final version, and describe it as a cautious, self-set limit, not an official one. -->
