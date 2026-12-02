<div align="center">

# StoreFit

**One question in. A store you can walk into.**

<h3>🥈 2nd Place &nbsp;·&nbsp; 🎤 Best Pitch</h3>

<sub>Flashpoint.AI × CUB Columbia AI Club Hackathon · Nov 2026 · 30+ teams · <a href="https://www.linkedin.com/posts/shelley-huang-385566280_ai-aiagents-mcp-ugcPost-7531386494666719232-pMdr/">announcement</a></sub>

<br><br>

<a href="https://lzxgetoffearly-a11y.github.io/Flashpoint_Hackthon_StoreFit/storefit-promo.mp4"><img src="docs/promo-cover.gif" alt="StoreFit highlights: Google 3D flyover, LiDAR point cloud, 3D layout, walk-in. Click to watch the film." width="100%"></a>

[![Watch the film](https://img.shields.io/badge/▶%20Watch%20the%20film-50s-111111?style=for-the-badge)](https://lzxgetoffearly-a11y.github.io/Flashpoint_Hackthon_StoreFit/storefit-promo.mp4)
[![Try it live](https://img.shields.io/badge/Try%20it%20live-→-111111?style=for-the-badge)](https://lzxgetoffearly-a11y.github.io/Flashpoint_Hackthon_StoreFit/)

</div>

---

## What it is

StoreFit helps a first-time owner open a small cafe in New York. It ranks real vacant storefronts on live NYC open data, then fits a counter, queue and seats into the chosen space in 3D, inside the real building, and checks them against accessibility and building rules.

On top of it sits an **AI research agent**. Give it one question, and it designs its own surveys through the Flashpoint MCP, changes its mind as answers come in, and ends with a layout you can walk through.

<img src="docs/google3d-2905-broadway.jpg" alt="StoreFit's Fit Lab placing a cafe layout inside 2905 Broadway on Google 3D tiles" width="100%">

## The question we gave it

> What kind of cafe should open in the vacant storefront at **2905 Broadway**, next to Columbia: who should it serve, what should it offer, and which layout should we build?

Nobody told the agent what to ask, whether to run a second round, or when to stop.

## How it works

![The agent loop](docs/agent-loop.gif)

1. **Guess.** Five hypotheses, each with a confidence level.
2. **Ask.** A branching survey: customers and cafe workers see different questions.
3. **Update.** "Demand is mostly takeaway" fell from 50% to 25%.
4. **Ask sharper.** Round 2 targets exactly what is still split.
5. **Decide.** It stops when another round would not change the answer.

| Heard in round 1 | Asked in round 2 | Result |
|---|---|---|
| Layouts tied 2–2–1 | 21 busier seats or 14 calmer ones? | **21 seats**, 3 to 2 |
| Some wanted a quiet corner | Make part of the room laptop-free at peak? | **A third of seats** |
| A cafe worker warned the rush blocks the door | Which service features matter most? | **Pickup shelf** first |

**Result:** a study-friendly, seat-rich cafe for Columbia students, built as the 21-seat layout with a laptop-free zone and a pickup shelf. Two survey rounds, about 35 minutes, $5.55 in Flashpoint calls.

> [!NOTE]
> The surveys were really built and sent through Flashpoint, and every decision was the agent's. Answers came from five AI-played test personas, so this shows the loop working, not real demand.

## Run it

```bash
cd agent && npm install
cp .env.example .env        # Flashpoint wallet key + Anthropic key
node agent.mjs --objective "your one question"
node agent.mjs --dry-run    # no emails, no USDC
```

More: [agent options](agent/README.md) · [product details and data sources](docs/STOREFIT.md)

---

<sub>Film music: "Chill Wave" Kevin MacLeod (incompetech.com), licensed under <a href="https://creativecommons.org/licenses/by/4.0/">Creative Commons: By Attribution 4.0</a>. Sound effects: Kenney (CC0). Map: © OpenStreetMap. Imagery: Esri/Maxar, Google. LiDAR: USGS 3DEP.</sub>
