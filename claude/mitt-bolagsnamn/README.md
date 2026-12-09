# Mitt Bolagsnamn för Claude

Kontrollera om ett svenskt företagsnamn troligen går att registrera hos Bolagsverket, direkt i Claude.

Pluginen ansluter till Mitt Bolagsnamns MCP-server (https://mcp.mittbolagsnamn.se) och lägger till en skill som visar Claude hur en kontroll går till: fråga efter verksamhetsbeskrivningen och företagsformen, kontrollera, visa bedömningen och ställ dess frågor.

- **Kontroll:** ett namn eller upp till tio förslag jämförs med Bolagsverkets register, varumärken hos PRV och EUIPO, världskända namn och domäner.
- **Bedömning:** grön, gul eller röd, med skälen och frågor som kan ändra bedömningen.
- **Hjälp:** att skriva verksamhetsbeskrivningen, och svar på hur Bolagsverket bedömer namn.

I Claude Code installerar du den med:

```
/plugin install mitt-bolagsnamn --marketplace ch-mindius-ai/mittbolagsnamn-plugins
```

Kontroller kräver ett konto på [mittbolagsnamn.se](https://mittbolagsnamn.se). Du loggar in med ditt konto första gången Claude använder tjänsten.

Bedömningen är en indikation, inte ett juridiskt besked. Det är Bolagsverket och PRV som fattar besluten.

- Guide: https://mittbolagsnamn.se/ai-tjanster
- Integritet: https://mittbolagsnamn.se/integritet
- Villkor: https://mittbolagsnamn.se/villkor
- Kontakt: https://mittbolagsnamn.se/kontakt
