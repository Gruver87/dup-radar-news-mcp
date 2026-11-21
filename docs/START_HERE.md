# Start here (plain language)

**What:** MCP server that returns **read-only** market digests (movers, funding extremes, listings-style summaries).  
Can run on **fixtures** — no KuCoin trading keys.

**Not:** an order placer. Never sends buy/sell.

```powershell
cd dup-radar-news-mcp
python -m pip install -e ".[dev]"
.\scripts\demo.ps1   # or: make demo
```

Wire into Cursor via [`dup-lab`](https://github.com/Gruver87/dup-lab) bootstrap (writes `.cursor/mcp.json`).

RU: «новостной» MCP для радара — только чтение/дайджесты, без ордеров. Демо без ключей.
