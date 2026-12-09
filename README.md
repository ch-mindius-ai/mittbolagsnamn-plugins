# Mitt Bolagsnamn – plugins och appar

Publika plugins och appar för att ansluta till [Mitt Bolagsnamn](https://mittbolagsnamn.se) så att användaren kan testa svenska företagsnamn direkt i sin AI-assistent.

Alla ansluter till samma MCP-server, `https://mcp.mittbolagsnamn.se`. Bedömningen, reglerna och svaren kommer därifrån; paketen här lägger till en skill som visar AI-assistenten hur en kontroll går till.

| Mapp | För | Hur den används |
| --- | --- | --- |
| [`claude/mitt-bolagsnamn`](claude/mitt-bolagsnamn) | Claude (claude.ai, Claude Desktop, Claude Code) | Claudes katalog, eller i Claude Code: `/plugin install mitt-bolagsnamn --marketplace ch-mindius-ai/mittbolagsnamn-plugins` |
| [`chatgpt`](chatgpt) | ChatGPT | Packas som zip och skickas in till OpenAI:s katalog |

Utan plugin går det också att lägga till adressen som en egen anslutning: se guiderna för [Claude](https://mittbolagsnamn.se/ai-tjanster) och [ChatGPT](https://mittbolagsnamn.se/ai-tjanster/chatgpt).

Kontroller kräver ett konto på mittbolagsnamn.se. Bedömningen är en indikation, inte ett juridiskt besked. Det är Bolagsverket och PRV som fattar besluten.

## För oss som underhåller

- Skillen `kontrollera-foretagsnamn` finns i båda paketen och ska vara likadan; kontrollen i `.github/workflows/check.yml` stoppar annars.
- Ändra skillen eller texterna här, inte i appens repo. Verktygsnamnen ska finnas i MCP-servern (`check_name`, `check_names`, `get_quota`, `verksamhetsbeskrivning`, `hjalp`).
- ChatGPT: OpenAI tillåter inga priser, paket eller köpuppmaningar i texterna; kort beskrivning och namn högst 30 tecken. Inloggning till testkontot lämnas bara i OpenAI:s formulär, aldrig här.
- Claude: `claude plugin validate --profile directory claude/mitt-bolagsnamn` före inskick. Ikonen i första inskicket blir kvar.
- Ny plugin eller app: egen mapp, och en rad i tabellen ovan (och i `.claude-plugin/marketplace.json` för Claude).

Licens: MIT, se [LICENSE](LICENSE).
