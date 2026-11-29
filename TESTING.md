# CrossExamine AI: Testing and Known Limitations

---

## 1. Test approach

The extension depends on live websites, so it is tested in two ways:

1. **Simulated pages** check the logic quickly: sending, confirming, detecting errors and reading answers on pages built to imitate each site.
2. **Live testing** on the real ChatGPT, Claude and Gemini sites, signed in, is the final check before every release.

**Lesson learned:** simulated tests can pass while the live site still fails, because real sites have layouts, hidden labels and timing that simulations miss. No release is accepted on simulated tests alone.

## 2. Test matrix

Every release is checked across model combinations and Judge choices.

| Models taking part | Judge options to test |
|---|---|
| ChatGPT + Claude | ChatGPT, Claude |
| ChatGPT + Gemini | ChatGPT, Gemini |
| Claude + Gemini | Claude, Gemini |
| ChatGPT + Claude + Gemini | ChatGPT, Claude, Gemini |

Each combination is run with **"Start in new chat" both on and off.**

## 3. Scenarios

| # | Scenario | Expected result |
|---|---|---|
| 1 | Short prompt, all models signed in | All three stages complete; captured word counts look right |
| 2 | Long prompt producing long answers | Answers captured in full or shortened with a note; Judge prompt accepted |
| 3 | One selected model not signed in | Clear failure for that model; others continue |
| 4 | Model tab closed before Stage 1 | Tab opens automatically when "new chat" is on |
| 5 | Audit run before answers finish | Extension waits, or reports the answer is not ready |
| 6 | Judge run before audits finish | Extension explains what is missing and does not send |
| 7 | Site shows a temporary error | Failure reported clearly; prompt not sent twice |
| 8 | Several tabs open for the same model | The tab holding the current prompt is used |
| 9 | Model uses a "thinking" mode | The full answer is captured, not the thinking summary |
| 10 | Another extension modifies an AI site | Failure reported with diagnostics; documented as a limitation |

## 4. Regression checklist

Before each release:
- [ ] All rows of the test matrix pass on the live sites
- [ ] Panel never shows "Sent" for a prompt the site rejected
- [ ] Captured answers contain no hidden labels (such as "ChatGPT said:") or button text
- [ ] Model names are hidden in audit prompts
- [ ] Judge receives the other models' full audits and the label mapping
- [ ] Version number updated in `manifest.json`
- [ ] No API keys, personal file paths or internal notes in the package

## 5. Known limitations

- **Website changes.** The extension reads the AI websites. A layout change can break a stage until the extension is updated.
- **Other extensions.** Extensions that modify the AI websites can interfere with answer capture.
- **Sign-in required.** The user must be signed in to every selected model.
- **Usage limits.** Each AI service's own message limits still apply.
- **Long answers.** Very long answers are shortened before sharing, so an auditor may miss content near the end.
- **Bias.** Hidden names reduce brand bias but do not remove it, especially with two models. The Judge may favour its own answer.
- **Not a source of truth.** Models can share the same mistakes. Agreement between models is not proof of correctness.
