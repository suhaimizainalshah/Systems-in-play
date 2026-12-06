![ESD Systems at Play — a sustainable development dilemma simulation for 3–5 players](assets/banner.png)

# ESD Systems at Play

**A sustainable development dilemma simulation for 3–5 players, designed for facilitated workshops.**

An educational simulation, not a forecast: the countries, dilemmas and outcomes are invented to prompt discussion.

Three to five teams each lead a fictional country through five rounds of sustainable development dilemmas: a resource rush, a migration wave, an energy grid bid, a curriculum reform vote, and a drought-year reckoning. Every country starts equal. The winner is not the richest — it is the country with the highest **ESD Index**, the average of Ecological Health, Social Cohesion and Knowledge Capacity.

No accounts. No server. No data leaves the room: the whole game is a single web page that runs offline in the browser.

**Play it now:** https://aibenar.dev/Systems-in-play/
**Also on itch.io:** https://suhaimizs.itch.io/systems-in-play

## Who it is for

- **Facilitators and trainers** running workshops on sustainable development, systems thinking, or public policy — in classrooms, civil service training, youth programmes, or community settings.
- **Educators** teaching Education for Sustainable Development (ESD), economics, geography, or civics, who want a 60–90 minute activity that makes trade-offs tangible instead of theoretical.
- **International organisations and their partners** — the game is built around the same tensions real development decisions involve: short-term incentives pulling against long-term ecological and social wellbeing. It works in English today, and every interface string lives in one `STRINGS` object at the top of the script, so translating it is a single-file job. See `FACILITATOR.md` for a run-of-show and `MULTIPLAYER.md` for the planned multiplayer phase.

## In play

![Set up: choose 3–5 teams, rename them, set a seed and timers](assets/screenshot-setup.png)

![Round 1 revealed: delta chips, ESD Index sparklines, betrayal tags and the round log](assets/screenshot-reveal.png)

![Debrief: the facilitation question, final standings and each country's story](assets/screenshot-debrief.png)

## The pedagogy, in two paragraphs

Real sustainable development rarely fails because people do not understand the problem. It fails because short-term incentives — profit, political survival, national advantage — pull against long-term ecological and social wellbeing. The simulation puts players in the seat of fictional national leaders facing exactly that tension: every round offers a genuinely tempting option that trades away ecological health or social trust for economic gain, alongside slower, less flashy options that preserve them. Because the win condition scores sustainability rather than wealth, the game makes visible what standard economic thinking often hides — that "growth" achieved by depleting shared resources or breaking trust is not actually a win.

The learning happens in the debrief, not in the score. Choices are made in secret and revealed together, so the room sees who chased quick credits and who held the line. Option D in every round is a collusion play — a secret deal with another country that can be honoured or betrayed — which turns abstract talk about trust and cooperation into something the group has just lived through. The console ends with a facilitation question, a per-country story of what happened, and a printable handout, so the conversation the game starts is the point of the game. The session arc — decide, see the consequences, reflect together — follows the experiential learning cycle, and the token dynamics draw on systems thinking about stocks, flows and feedback (see References).

## References

The simulation's design draws on these sources:

- UNESCO (2020). *Education for Sustainable Development: A Roadmap (ESD for 2030).* UNESCO. The framework behind the game's ESD framing and learning objectives: [unesco.org/en/education-sustainable-development](https://www.unesco.org/en/education-sustainable-development).
- United Nations (2015). *Transforming our world: the 2030 Agenda for Sustainable Development.* The Sustainable Development Goals, including Target 4.7 on education for sustainable development: [sdgs.un.org/goals](https://sdgs.un.org/goals).
- Meadows, D. H. (2008). *Thinking in Systems: A Primer* (D. Wright, Ed.). Chelsea Green Publishing. ISBN 978-1603580557. The systems-thinking lens behind the token dynamics — stocks, flows, feedback and leverage points: [penguinrandomhouse.com](https://www.penguinrandomhouse.com/books/801035/thinking-in-systems-by-donella-meadows/).
- Kolb, D. A. (1984). *Experiential Learning: Experience as the Source of Learning and Development.* Prentice Hall. The experiential learning cycle behind the decide–reveal–debrief arc: [learningfromexperience.com](https://learningfromexperience.com/).
- Axelrod, R. (1984). *The Evolution of Cooperation.* Basic Books. The repeated-game logic behind the betrayal mechanic: cooperation survives when players expect to meet again: [basicbooks.com](https://www.basicbooks.com/titles/robert-axelrod/the-evolution-of-cooperation/9780465005642/).
- Farrell, J., & Rabin, M. (1996). Cheap Talk. *Journal of Economic Perspectives, 10*(3), 103–118. Why non-binding pledges still help people coordinate when interests partly align: [doi.org/10.1257/jep.10.3.103](https://doi.org/10.1257/jep.10.3.103).
- Hardin, G. (1968). The Tragedy of the Commons. *Science, 162*(3859), 1243–1248. The case that shared resources are overused when the benefit is private and the cost is shared: [doi.org/10.1126/science.162.3859.1243](https://doi.org/10.1126/science.162.3859.1243).
- Ostrom, E. (1990). *Governing the Commons: The Evolution of Institutions for Collective Action.* Cambridge University Press. The counter-evidence: communities do sustain shared resources, when they build the right institutions: [cambridge.org](https://www.cambridge.org/core/books/governing-the-commons/7AB7AE11BADA81E446FAAA6E9988B5F2).
- World Commission on Environment and Development (1987). *Our Common Future.* Oxford University Press. The Brundtland definition of sustainable development, still the standard one: [en.wikipedia.org/wiki/Our_Common_Future](https://en.wikipedia.org/wiki/Our_Common_Future).

## How to run a workshop

Full run-of-show in [`FACILITATOR.md`](FACILITATOR.md). The short version:

| Block | Time | What happens |
| --- | --- | --- |
| Setup and rules | 10 min | Open the page, pick 3–5 countries, rename teams if you like, start |
| Play (5 rounds) | 25–35 min | Read each scenario aloud, run the discussion pauses on rounds 2 and 4, reveal outcomes together |
| Debrief | 20–30 min | Facilitation question, per-country stories, choice history, "What surprised you most?" |

One device runs the console; teams call out choices, or each team reads from a shared screen. The console works on a projector (presenter mode: large type, high contrast, choices hidden until reveal), on laptops, and on phones.

Before play, or with the debrief, read the [background reading](background-reading.html): why the game works the way it does, what it gets right about sustainable development decisions, and where it simplifies. Running a workshop? The [facilitator guide](facilitator.html) is the full run-of-show, also in the repo as [`FACILITATOR.md`](FACILITATOR.md).

## How to play

1. Open `index.html` — or the live link above — in any modern browser.
2. Choose how many countries play (3–5), rename the teams, optionally set a session seed and round timers, and start.
3. Each round, every country secretly picks one option (A–D). Option D is a collusion play: pick a partner country. If both sides honour the deal, both gain; if one side betrays it, the betrayer gains more and the betrayed loses.
4. The facilitator clicks **Reveal outcomes**. Outcomes resolve inside hidden ranges, so the same choice never produces identical results twice — just like real policy consequences.
5. After 5 rounds, the debrief screen shows the final standings, each country's story, a full choice history, and a feedback prompt. Export the session as CSV or JSON, copy a text summary, or print the debrief handout.

## What is new in this rebuild

The original itch.io version was a single-file console. This rebuild keeps it a single playable file and adds, for workshop use:

- **Secret ballot** — choices show as "locked in", never the option, until the reveal.
- **Facilitator controls** — per-round countdown timer (configurable), pause, lock/unlock, go back one round, skip a round.
- **Animated reveal** — count-up numbers and delta chips per token, announced to screen readers.
- **ESD Index sparklines** — one small trend chart per country, no chart library.
- **Choice history** — a per-country timeline of every choice, visible in the debrief.
- **Debrief upgrade** — the facilitation question, per-country stories (betrayals, collapses, steady hands), a printable handout.
- **Export** — the session downloads as CSV and JSON (choices, deltas, standings, feedback) for facilitators and researchers.
- **Save/resume** — the session persists in the browser; a refresh does not lose the game.
- **Onboarding** — the setup screen explains ESD, the learning objectives, timing, group size and the facilitator's role.
- **Custom names, seeded sessions, presenter mode, offline fonts** — and all UI strings in one `STRINGS` object for translation.

See `scenarios.json` for the content model: the five scenarios live in a separate, documented JSON file so facilitators can adapt them without touching code. The page still works standalone — if the JSON cannot be fetched (for example on itch.io, where only one HTML file is uploaded, or from `file://`), it falls back to an embedded copy.

## Host it yourself

**GitHub Pages (recommended):** fork this repo, go to Settings → Pages, and choose "Deploy from a branch" with the `main` branch and the root folder. The game is live at `https://<your-username>.github.io/Systems-in-play/`. No build step, no server.

**Offline:** download `index.html` and open it in a browser. Everything is inline except `scenarios.json`, which the page falls back from gracefully — the game is fully playable with no network at all.

**itch.io:** upload `index.html` as an HTML5 project, as before. The embedded copy of the scenarios is used automatically.

## Customise the scenarios

Edit `scenarios.json`. Each scenario has a title, a dilemma description, a one-line discussion prompt, a `negotiation` flag (true opens a discussion pause), and exactly four options (A–D) with token-delta ranges `[min, max]`. Set `collude: true` on an option to make it a secret deal, with `betrayBonus` (what the betrayer gains) and `betrayedPenalty` (what the betrayed loses). The format is documented inside the file. Keep the token keys (`credits`, `eco`, `cohesion`, `knowledge`) unchanged — the game code depends on them.

## Multiplayer

Phase 2 adds an optional room server: the facilitator creates a room, players join on their own phones by code or link and pick privately, and the console reveals. The static single-file game stays the core, so it keeps working on GitHub Pages and itch.io with no server. See [`MULTIPLAYER.md`](MULTIPLAYER.md) for the design.

## Licence

- **Code (index.html and tooling):** MIT — see [`LICENSE`](LICENSE).
- **Scenario content (`scenarios.json`, in-game text):** CC BY 4.0 — you may adapt and share it, with attribution to ESD Systems at Play.

## Credits

Designed and built by [Suhaimi Bin Zainal Shah](https://aibenar.dev/) — educator, former Singapore Ministry of Education teacher and educational technology officer, MSc International Social and Public Policy (LSE, Distinction). The simulation grew out of classroom and youth-development practice, and out of the conviction that sustainable development is learned by deciding, not by being told.
