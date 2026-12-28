# Door V - The Workbench (28 Dec 2026)

Agent: Claude Code transcript format (JSONL role/content)

## What was done

Workflow: `.github/workflows/door5-workbench.yml`
Run: https://github.com/Aminhardi72/advent-of-0g-starter/actions/runs/52212084153 (success, 33s, 2026-12-28)

Commands run in GitHub Actions with the existing pc.0g.ai API key from the `ZG_API_KEY` repository secret (value never printed or committed):

```bash
pip install 0gm-memory
0gm-memory status
0gm-memory save door5-session.jsonl
0gm-memory ask "why did we choose a public GitHub repo proof instead of an X post?"
npm run ask -- "What did I save today?"
```

## Result

- `0gm-memory save door5-session.jsonl`: buffered 4 messages (2 user, 2 assistant), about 145 tokens. As the door brief notes, a save needs about 70K tokens to flush to the wallet, so this small session waits in the local buffer and ask still searches it.
- `0gm-memory ask` returned verbatim quotes from the buffered session, including: "use the public GitHub fork Aminhardi72/advent-of-0g-starter as proof instead of an X post, because the door form accepts a public gist or repo" and "keep the X-0G-Source-Id advent-of-0g campaign header on every 0GM-2.0 call". Cost reported by the tool: $0.0049.
- `npm run ask -- "What did I save today?"` also ran today from the same pc.0g.ai account, sending the campaign header `X-0G-Source-Id: advent-of-0g` as the brief requires (0gm-memory itself does not send it).

Session transcript: `door5-session.jsonl` in this repo.
