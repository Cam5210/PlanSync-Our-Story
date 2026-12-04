# PlanSync Our Story

Click-through sales graphics in the current PlanSync brand. `index.html` is the home screen: pick a version there; every deck has an "All versions" button back to it. Open a file in a browser and click (or press →) to advance, ← to go back.

- `origin-story.html`: the full PlanSync story deck (internship, disconnected data, Ed, Tahmid and AI, the record, firm-wide sharing, reports and AI, the tradeoff, Shane and Viserly, secure, modular, the team).
- Versions of the same deck, for what the buyer cares about (each also works as a phone scroll):
  - `origin-story.html`: everything (46 clicks).
  - `short.html`: the short story (23 clicks).
  - `record.html`: system of record only, no Viserly arc.
  - `viserly.html`: Viserly only: the participant opportunity, Shane, what Viserly does, then the company and team.
  - To add a slide to a version, add `record: true` (or `viserly:` / `short:`) to that step in `STEPS`; use an object like `{h: "...", p: "..."}` to rewrite its text for that version only.
- `data-problem.html`: the standalone "disconnected plan data" slide.
- `img/`: team photos and logos used by the pages.
