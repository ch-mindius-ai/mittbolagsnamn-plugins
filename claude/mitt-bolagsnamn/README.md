# Mitt Bolagsnamn for Claude

Check whether a Swedish company name is likely to be registrable at the Swedish Companies Registration Office (Bolagsverket), right in Claude.

The plugin connects to Mitt Bolagsnamn's MCP server (https://mcp.mittbolagsnamn.se) and adds a skill that shows Claude how a check goes: ask for the business description and the company form, run the check, show the assessment and ask its questions.

- **Check:** one name or up to ten suggestions are compared with Bolagsverket's register, trademarks at PRV and EUIPO, world-famous names and domain names.
- **Assessment:** green, yellow or red, with the reasons and questions that could change it.
- **Help:** writing the business description, and answers on how Bolagsverket assesses names.

The service answers in Swedish. In Claude Code, install it with:

```
/plugin install mitt-bolagsnamn --marketplace ch-mindius-ai/mittbolagsnamn-plugins
```

Checks require an account at [mittbolagsnamn.se](https://mittbolagsnamn.se); you sign in with it the first time Claude uses the service. The assessment is an indication, not a legal decision. Bolagsverket and PRV make the decisions.

- Guide: https://mittbolagsnamn.se/ai-tjanster
- Privacy: https://mittbolagsnamn.se/integritet
- Terms: https://mittbolagsnamn.se/villkor
- Contact: https://mittbolagsnamn.se/kontakt

## På svenska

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
