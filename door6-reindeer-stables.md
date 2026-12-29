# Door VI - The Reindeer Stables

Agent: Comet (0GM-2.0, via the Advent starter kit `src/tool.ts`)

## Tool given to the agent

`add_to_gift_list` - adds a gift idea for a person to a saved gift list (`data/gifts.json`), called by the model through function calling.

## Run

- Workflow: `.github/workflows/door6-reindeer-stables.yml`
- Run: https://github.com/Aminhardi72/advent-of-0g-starter/actions/runs/52429078518 (success, 20s, 2026-12-29)
- Command: `npm run tool -- "Add a winter scarf for Budi to his gift list"`
- API key: GitHub secret `ZG_API_KEY` on this repo (value not shown here)
- Campaign header: `X-0G-Source-Id: advent-of-0g` (set in `src/lib/client.ts`)

## Result from the run log

```
[tool] add_to_gift_list({"person": "Budi", "gift": "winter scarf"}) -> {"ok":true,"count":1,"list":["Budi: winter scarf"]}
Comet: I've added a winter scarf to Budi's gift list. It's now the first item on his list!
```

The agent remembered Budi's gift list across the tool call and quoted it back.
