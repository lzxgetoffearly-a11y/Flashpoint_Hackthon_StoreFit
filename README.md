<div align="center">

# StoreFit Research Agent

**One objective in. A store layout out.**

An autonomous research agent that designs its own surveys through the Flashpoint MCP,
changes its mind as answers come in, and ends with a cafe layout you can walk through in 3D.

[![Watch the demo](https://img.shields.io/badge/▶_Watch_demo-2:46-000000?style=for-the-badge)](https://lzxgetoffearly-a11y.github.io/Flashpoint_Hackthon_StoreFit/agent-demo.mp4)
[![Live app](https://img.shields.io/badge/Live_app-open-0A84FF?style=for-the-badge)](https://lzxgetoffearly-a11y.github.io/Flashpoint_Hackthon_StoreFit/)
[![Run log](https://img.shields.io/badge/Run_log-REPORT.md-555555?style=for-the-badge)](agent/runs/2026-11-22T05-58-32/REPORT.md)

[![2nd place · Best Pitch](https://img.shields.io/badge/🥈_2nd_place-Best_Pitch-C0C0C0?style=for-the-badge)](https://www.linkedin.com/posts/shelley-huang-385566280_ai-aiagents-mcp-ugcPost-7531386494666719232-pMdr/)

**🥈 2nd place and Best Pitch** at the Flashpoint.AI × CUB Columbia AI Club Hackathon (30+ teams, 10+ finalists).

<sub>Flashpoint MCP Challenge · Flashpoint AI × CUB Hackathon · Nov 2026</sub>

<br>

[![StoreFit research agent demo: click to play](docs/agent-demo-cover.jpg)](https://lzxgetoffearly-a11y.github.io/Flashpoint_Hackthon_StoreFit/agent-demo.mp4)

</div>

---

## The objective

> Figure out what kind of cafe we should open in the vacant storefront at **2905 Broadway**, next to Columbia University: who it should serve, what it should offer, and which layout to build.

That sentence is the only input. Nobody told the agent which questions to ask, whether to run a second round, or when to stop.

## At a glance

| | |
|---|---|
| **Survey rounds** | 2, both designed, published and sent by the agent |
| **Run time** | ~35 min (run `2026-11-22T05-58-32`) |
| **Flashpoint spend** | $5.55 USDC across 13 MCP calls |
| **Decision** | A study-friendly, seat-rich cafe, built as the **Max seating** layout (21 seats) |

## How it works

![The agent loop: guess, ask a branching survey, update beliefs, ask a sharper follow-up, decide when to stop](docs/agent-loop.gif)

1. **Guess first.** Five hypotheses, each with a confidence level, before any data.
2. **Check what it can.** It runs StoreFit's layout planner to see what the room holds (9, 14 or 21 seats) and pulls Flashpoint demographics for the address.
3. **Ask.** It writes a branching survey: customers and cafe workers see different questions.
4. **Update.** It reads the answers and revises every hypothesis.
5. **Ask sharper.** It writes a follow-up aimed at exactly what is still unsettled.
6. **Decide.** It stops when another round would not change the answer.

## What changed its mind

**Round 1** came back split (Max seating 2, Balanced 2, Grab-and-go 1), and the agent revised its beliefs:

| Hypothesis | Before | After round 1 |
|---|:---:|:---:|
| Demand is mostly quick takeaway | 50% | **25%** |
| A real group wants to sit and study for hours | 55% | **70%** |
| Sofas are valued less than tables and banquettes | 35% | **60%** |
| Best layout | Balanced 40% | **Max seating 45%** |

**Round 2** turned each open question from round 1 into a direct trade-off:

| Heard in round 1 | Asked in round 2 | Result |
|---|---|---|
| Layouts tied 2–2–1 | 21 busier seats or 14 calmer ones? | **21 seats**, 3 to 2 |
| "One person on a sofa holds three seats" | Swap the sofa for 4–5 more tables? | Split, 2–2–1 |
| Some wanted a quiet corner | Make part of the room laptop-free at peak? | **A third of seats**, 3 of 5 |
| A cafe worker warned the class-change rush blocks the door | Which service features matter most? | **Pickup shelf** first, 3 of 5 |

> **One chain, end to end:** answering "cafe owner or worker" unlocked an operator question → that answer exposed the queue problem → round 2 tested a pickup shelf → it ranked first → it is in the final recommendation.

## The result

<img src="docs/final-layout.png" alt="The Max seating layout at 2905 Broadway in StoreFit's 3D Fit Lab, with its fit checks" width="100%">

**A study-friendly, seat-rich neighbourhood cafe for Columbia students and staff**, with outlets at tables, a laptop-free zone and an order-ahead pickup shelf kept away from the seats, built as the **Max seating** layout (21 seats).

The agent is candid about its limits: the layout won by one vote, it still fails the one-exit check and needs a design professional, and two of its own survey questions may have been worded poorly.

<details>
<summary><b>The full run, step by step</b></summary>
<br>

- **Demographics.** Flashpoint `demographics` returned county-level data (all of Manhattan), so the agent relied on its own survey for the local picture.
- **Round 1 survey.** Single choice, drag-to-rank of five seating styles, multi-select and open text. The first question (who are you?) routes customers to habit questions and operators to "What is the biggest risk with a ~23×47 ft cafe like this?" Both paths rejoin for layout questions. It ran Flashpoint's survey check, then published and sent the invitations itself. [Survey](https://flashpointopinions.com/bd639614-5465-45e7-836a-90255c3c9229)
- **Round 2 survey.** Opens by quoting both round-1 camps ("more small tables so everyone can sit" vs "fewer, nicer seats with a quiet corner"). Mid-brief, the agent wrote "Wait, instead ask" and replaced a vague question with a concrete trade-off; it also swapped a 0–10 slider for Yes / Maybe / No. Operators get a staffing question instead of two customer ones. [Survey](https://flashpointopinions.com/55d4c1dc-fa98-4676-a65b-3be8b2c1f8b0)
- **Failure handling.** The round-2 send timed out after 600 s. Instead of resending blindly, the agent asked Flashpoint for the status (7 invitations sent). When the first read showed no answers, it waited and read again.
- **Stopping.** After round 2 it raised "Max seating is best" to 55%, added a new hypothesis (laptop-free zone and pickup shelf are worth building, 55%), and stopped with one round of its limit unused.

Every brief, Flashpoint reply and payment receipt is in [`REPORT.md`](agent/runs/2026-11-22T05-58-32/REPORT.md); the raw events are in `log.jsonl`.

</details>

> [!NOTE]
> **About the answers.** The surveys were really built, published and sent through the Flashpoint MCP, and the agent made every decision itself. The responses came from five AI-played test personas (an undergraduate, a graduate student, a staff member, a resident and a cafe worker), so they show the loop working end to end, not real demand. With a real panel the same code runs unchanged.

## What we built

| | |
|---|---|
| 🧰 **Six tools** | Flashpoint surveys, Flashpoint demographics, wait for responses, a belief notebook, StoreFit's 3D layout planner, finish |
| 🧠 **Enforced learning** | The agent cannot finish until it has updated its notebook with the latest results |
| 🏠 **A real decision** | The layout planner is a tool, so the answer is a checked store, not a paragraph |
| 🛡️ **Safe autonomy** | Budget and round limits in code, a full decision log, and a resume that never blindly resends a survey |

## Run it

Requires Node 20+. All flags are in [`agent/README.md`](agent/README.md).

```bash
cd agent && npm install
cp .env.example .env        # add your Flashpoint wallet key and Anthropic key
node agent.mjs --objective "your one objective"
node agent.mjs --dry-run    # rehearse: no emails, no USDC
```

Each run writes `agent/runs/<id>/` with `REPORT.md` (readable account), `log.jsonl` (every event), `state.json` and `storefit-scene.json`.

## StoreFit, the product underneath

StoreFit won **2nd place and Best Pitch** at the hackathon. It helps a first-time owner open a small cafe in New York. It ranks real vacant storefronts near Columbia using live NYC open data, then fits a counter, queue and seats into the chosen space in 3D and checks them against accessibility and building rules.

**[Try it live](https://lzxgetoffearly-a11y.github.io/Flashpoint_Hackthon_StoreFit/)** (no login): click **Start a search** → pick **2905 Broadway** → **Fit a cafe in this space**.

Data sources, business model, the main-track write-up and local setup are in [`docs/STOREFIT.md`](docs/STOREFIT.md).
