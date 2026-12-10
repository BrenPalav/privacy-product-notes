# Hermes Agent: first-run notes from a new user

*Brenda Palavicino, December 2026. Independent notes from my own test of Hermes Desktop on a MacBook.*

**Why I did this.** I started where a new user starts: I installed Hermes Desktop from hermesagent.com, chose the free path and gave it a first prompt, one real task and a restart test, watching for the moments that build or break trust.

## 1. What I did

| Step | What happened |
|---|---|
| **Install and setup** | Desktop app, then *Free, start now*: no account, no API key. I was chatting within minutes. |
| **First prompt**: what can you do? | Clear three-bullet answer that ended with an invitation to start a task. It also listed email, calendar, shell and browser access in one go. |
| **Web task**: read a docs page and list what could confuse a new user | Worked for 1 min 6 s on the free model. The answer was accurate and specific: it even read the page's `.md` version. |
| **Resume**: quit the app and reopen | The conversation and its trace were still there. |

## 2. What worked well

- **Almost no barrier to the first useful result.** The free model produced real value on the first real task.
- **Resilience.** When its first tool failed, the agent recovered on its own and still delivered.
- **Memory of the session** survived a full restart.

## 3. Where I would look as a PM

![Trace of the web task](img/hermes-trace.png)

*From the trace of my web task (expanded from "Worked for 1m 6s").*

- **The free path's first web task hit an unconfigured tool.** The trace shows "webextract failed ... need to set web.extract backend", then a fallback to the browser. The user never sees this unless they open the trace. **My call:** ship a working web.extract default on the free path, or show a one-line notice when a tool is missing. P0, because it hits the first real task.
- **The agent considered changing its own config.** Its reasoning included "Maybe use terminal to set config?" before it chose the browser. **My call:** any change to the agent's own config or tools needs explicit approval, shown in plain language. P0 for trust.
- **The steps exist but are hidden.** They sit under a collapsed "Worked for 1m 6s". **My call:** show the current step as one live line while it works, keep the full trace collapsed. P1.
- **Capabilities before permissions.** The first reply offers email, calendar, shell and browser access, but no word on what needs approval. Web reading happened with no prompt, which is reasonable. **My call:** add one sentence to the first reply on what runs freely and what always asks first. P1, cheap to ship.

## 4. Metrics I would track

- Time from first launch to first useful answer, and the share of free-path users who finish a first tool task.
- Tool failure and silent fallback rate on the default setup.
- Day 2 and day 7 return, and conversion from the free model to Nous Portal.

**Sources:** hermesagent.com (Quickstart, Installation, Official Domains); my own test of Hermes Desktop on macOS, December 2026, using the free path.
