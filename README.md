# Intelligent UI

A workaround for Intelligent UI with GPT 6.3 Astra.

**Limitations:**
- It's slower than Sol
- Drawings can be wrong
- Some of the ready-made visuals use ChatGPT's own study visuals in an undocumented way

**To install it:**
1. Download `intelligent-ui.skill`
2. Go to chatgpt.com/skills, click Add, then "Upload from your computer"
3. Put this at the top of your custom instructions, so that it draws without being asked:

```
Open `intelligent-ui` silently every turn. After a model switch or short why, draw the reason, even after practice. Astra runs a command then visualize. Give each idea its own view, unasked. Prose links them. Short means few words, not few views. One view is rarely enough. Practice shows givens only.
```
