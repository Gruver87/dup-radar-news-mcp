<p align="center">
  <a href="https://github.com/Gruver87">
    <img src="https://raw.githubusercontent.com/Gruver87/Gruver87/main/assets/card-dup-radar-news-mcp.png" alt="dup-radar-news-mcp — Real-Time Market Digest MCP Server" width="880" />
  </a>
</p>

# DUP Radar News MCP

[![ci](https://github.com/Gruver87/dup-radar-news-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/Gruver87/dup-radar-news-mcp/actions/workflows/ci.yml)

**Read-only MCP-дайджесты для [DUP Market Radar](https://github.com/Gruver87/dup-market-radar): 1h movers, funding extremes (только отображение), listings, status. Не торговый бот. Не финансовый совет.**

## Tools

| Tool | Что делает |
|------|------------|
| `radar_market_status` | ok / age / sector counts |
| `radar_digest_1h` | gainers/losers (отказ при `ok=false`) |
| `radar_funding_extremes` | \|funding\| board · `futures_auto=false` |
| `radar_listings_board` | listings sector |
| `radar_news_policy` | hard policy JSON |

## Установка

```bash
git clone https://github.com/Gruver87/dup-radar-news-mcp.git && cd dup-radar-news-mcp
python -m pip install -e ".[dev]"
make demo   # fixtures, без живого Radar
# Windows: .\scripts\demo.ps1
```

Скопируй `mcp.json` в Cursor MCP (при необходимости `RADAR_API_KEY`).

## License

MIT — [`LICENSE`](LICENSE). Author: **Uladzimir Dabranski** · DUP Labs
