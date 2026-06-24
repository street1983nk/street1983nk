## Khaled Cherif

Independent developer based in Hamburg, building open-data infrastructure for German cities.

### InfraNode: the open-data API for Germany

[InfraNode](https://infranode.dev) is a free, keyless REST API and MCP server that normalizes German public-infrastructure open data across **84+ cities** behind one consistent interface.

Around 20 categories: weather (DWD), air quality (UBA), public transit incl. realtime departures, traffic, electricity prices (SMARD), land values (BORIS), parking, charging, water levels, rooftop solar, demographics and more. No API key, no account. Every response carries per-record license and attribution.

```bash
curl https://infranode.dev/api/v1/cities/koeln/weather
```

- Docs and city coverage: https://infranode.dev
- MCP server (45 read-only tools for AI agents): https://mcp.infranode.dev
- Source code: https://github.com/street1983nk/infranode (Apache-2.0)

Built with Python and FastAPI.
