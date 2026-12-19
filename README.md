# Hausklasse MCP server

German energy certificates (Energieausweis) for homes: which one you need, what data, order status.

Remote MCP server, Streamable HTTP, **no sign-in**: `https://hausklasse.com/mcp`. Official MCP Registry name: `com.hausklasse/hausklasse`. Docs: https://hausklasse.com/agents

## Tools

- `check_which_energy_certificate`: Use this when someone in Germany needs an Energieausweis for a house or apartment building (to sell, rent or replace an expiring one) and asks which kind they need or may choose: Verbrauchsausweis (consumption-based, 59 €) or Bedarfsausweis (demand-based, 119 €). Applies Hausklasse's rule check (§ 80 Abs. 3 GModG until 31 Dec 2026, free choice from 1 Jan 2027) and returns which certificates are allowed and why (German reason as on the site), price and delivery time, or the one follow-up question to answer, plus an order_link that opens the questionnaire prefilled. Do not use for offices, shops or other non-residential buildings. Prices incl. VAT; checking is free.
- `get_energy_certificate_checklist`: Use this when someone ordering a German Energieausweis asks what information, bills or photos they need: returns every question Hausklasse's order form asks for the Verbrauchsausweis (59 €) or the Bedarfsausweis (119 €), the photos, and that the issuer may ask follow-up questions or request more documents. Do not use to decide which certificate applies: use check_which_energy_certificate. Free.
- `get_hausklasse_order_status`: Use this when a Hausklasse buyer asks where their energy certificate is. Pass the order page link from the confirmation email (hausklasse.com/bestellung/…) or its id. Returns the status (not paid yet, paid, being issued, ready, cancelled), the certificate kind, the promised date, whether photos are still missing, and the order page link. Returns nothing personal. Free.

## Connect

- **Claude** (web, desktop, mobile): Settings › Connectors › Add custom connector › `https://hausklasse.com/mcp?src=site`
- **Claude Code**: `claude mcp add --transport http hausklasse https://hausklasse.com/mcp`, or as a plugin: `/plugin marketplace add angelocastellani/hausklasse-mcp` then `/plugin install hausklasse@hausklasse-mcp`
- **Gemini CLI**: `gemini extensions install https://github.com/angelocastellani/hausklasse-mcp`
- **Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=hausklasse&config=eyJ1cmwiOiJodHRwczovL2hhdXNrbGFzc2UuY29tL21jcD9zcmM9Y3Vyc29yIn0=)
- **VS Code**: [Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522hausklasse%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fhausklasse.com%252Fmcp%253Fsrc%253Dvscode%2522%257D)
- **ChatGPT**: Settings › Apps › Advanced settings › Developer mode › Create app › `https://hausklasse.com/mcp?src=chatgpt`
- **Any agent with skills**: `npx skills add angelocastellani/hausklasse-mcp` (skill `german-energy-certificate`)
- **No MCP?** POST JSON to `https://hausklasse.com/agent-api/v1/<tool>` ([OpenAPI](https://hausklasse.com/agent-api/v1/openapi.json)).

## Privacy and support

The server logs each call (time, tool, the client app's name, a daily hash of the network address) to count use; it does not keep what you ask. Privacy: https://hausklasse.com/privacy · Support: hello@hausklasse.com · Run by Shoshin Labs.

This repo holds only the manifests and docs that let agents install the hosted server; the service itself runs at https://hausklasse.com.
