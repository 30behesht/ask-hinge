# Ask Hinge

[Open the notebook](https://30behesht.github.io/ask-hinge/) · [Quest #23941](https://github.com/pollinations/pollinations/issues/23941)

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Explore a claim in five moves. Notice something, name an assumption, predict, test a counterexample, then teach it back in your own words. Try the free scripted lesson on shadows or connect to Pollinations and bring a question of your own.

Each live turn uses the topic and earlier answers to pose a single question. Request a smaller example or a different angle without losing your draft. The interface checks for a single question and rejects malformed output. This checks format, not the truth of every premise. Revisit an earlier answer to try a different path. Save a plain-text copy before replacing later steps. English and Persian UI.

## Local use

Serve this directory with python -m http.server 8000 and visit http://localhost:8000/. No build step, proxy, app secret or analytics. The polli-connect component handles consent. Live questions use the player's own Pollinations balance via the openai model on /v1/chat/completions, eligible for quest credit. Fonts load from Google Fonts and the sign-in component from jsDelivr.

Notes and drafts persist in this browser. Live requests send the topic and preceding conversation to Pollinations. Avoid sensitive data on shared devices. The fifth reflection is kept locally. New topic clears the notebook after confirmation.
