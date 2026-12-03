# clinical-ladder

Clinical ladder tools for Critical Care (NPD, Keck Medicine of USC), published with GitHub Pages at
https://scottbrickner.github.io/clinical-ladder/

| Path | What it is |
|---|---|
| `/` | Landing page linking each tool |
| `/topic-menu/` | In-Service Topic Menu. All cards come from `topic-menu/topics.json` |
| `/inservice-request/` | Unit In-Service Content Request form (moved from `unit-inservice-for`). It posts to the Power Automate flow, and the topic menu prefills it via `?topic=&title=` |

## Editing the topic menu (`topic-menu/topics.json`)
- To release a held topic, change its `"status"` from `"hold"` to `"live"`.
- To mark a topic claimed, set `"claimed": {"by": "Name", "unit": "5 West"}`. Reset it to `null` to reopen the topic.
- To change where Claim buttons go, edit `config.requestFormUrl`.
- Commit and push. GitHub Pages republishes in about a minute.

## Adding a new clinical ladder tool
Put the tool in its own folder (for example `/portfolio-checklist/`), then add a tile for it to the root `index.html`.
