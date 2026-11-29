# Changelog

<!-- VERIFY: replace with your actual version numbers and dates from the Chrome Web Store dashboard. -->

## Latest release (November 2026)

**Added**
- Choose any two models or all three. The Judge is chosen from the participating models.

**Improved**
- Leaner Judge prompt: the Judge reuses its own conversation, and receives the other models' full audits with a label mapping, instead of repeated copies of every answer. This fixed failures caused by input limits.
- More reliable answer capture across different page layouts.
- Clearer per-model status and error messages in the side panel.

**Fixed**
- Prompts reported as sent when the site had not accepted them.
- Hidden screen-reader labels captured instead of the real answer.

## First release (November 2026)

- Initial launch on the Chrome Web Store.
- Three-stage workflow: Broadcast, Blind Cross Audit and Judge across ChatGPT, Claude and Gemini.
