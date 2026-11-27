# CCNA Topic Practice

A static practice site for CCNA 200-301. Pick a topic, then skip, go back, jump to any question, flag questions, and filter by unanswered, wrong or flagged.

Live: https://louis-126.github.io/ccna-practice/

## Files

- `index.html` – the whole app (no build step, no dependencies)
- `questions.js` – 614 questions
- `images/` – exhibit images

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python -m http.server 8000
```

Progress is saved in the browser's localStorage, so it's per device and per browser.
