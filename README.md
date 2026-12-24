# WorkRadar
Prepared for Yash Pandit | MVP 1.0

## Run
Download the repository ZIP and open index.html in a modern browser. Alternatively run `python -m http.server 8000` from this directory and open http://localhost:8000. No dependencies or API keys required. Run `node test.js` for engine tests (Node.js required only for tests).

## Features
Overview, ranked priorities, activity timeline, attention queue, blocker resolution/reopening, rule-based assistant, mock integrations, configurable scoring weights. LocalStorage stores weights and blocker state where supported. Reset in Settings.

## Limitations
Five fictional tasks and six fictional events. No live integrations, real LLM, authentication, server, or production security. Refresh redraws local data. Source IDs are illustrative, not external links. Resolving a blocker does not close its underlying task. No hosted deployment. Browser interaction testing has not been performed; syntax and engine tests were run.

## Files
index.html (shell), style.css (responsive UI), engine.js (data and intelligence), app.js (interaction), test.js (engine tests), AI_Usage_and_Modifications.md (disclosure).
