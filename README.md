# CCNA Topic Practice

A static practice site for CCNA 200-301. Each topic works like a Moodle quiz: start numbered attempts in Test or Practice mode, skip, jump and flag questions, then submit for a score and review past attempts.

Live: https://louis-126.github.io/ccna-practice/

## Files

- `index.html` – the whole app (no build step, no dependencies)
- `questions.js` – 774 questions: 614 in the six CCNA topics, plus 160 original questions in the Extra Practice topic (subnetting drills, troubleshooting scenarios, and wireless, automation, security, IPv6, QoS and newer topics)
- `images/` – exhibit images

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python -m http.server 8000
```

Progress is saved in the browser's localStorage, so it's per device and per browser.
