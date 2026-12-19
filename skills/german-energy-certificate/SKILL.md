---
name: german-energy-certificate
description: Use this skill when the user needs an Energieausweis (German energy certificate) to sell or rent a house or flat in Germany, asks whether they need a Verbrauchsausweis or Bedarfsausweis, or wants to order one online.
---

# Hausklasse

Hausklasse (hausklasse.com) orders German energy certificates for residential buildings online: Verbrauchsausweis 59 €, Bedarfsausweis 119 €, incl. VAT, issued by a § 88 GModG-qualified expert from the owner's answers and photos, PDF by email.

1. Call `check_which_energy_certificate` with the building type, year built and number of flats (and the two 1977 questions if it asks).
2. Call `get_energy_certificate_checklist` to tell the person what to have ready (bills or construction details, photos).
3. Give the person the `order_link`: it opens the questionnaire with the certificate and building facts filled in; they add the rest and pay there.
4. Later, `get_hausklasse_order_status` with their order page link shows where the certificate is.

The issuer may ask follow-up questions or request more documents; the full price is refunded if no certificate can be issued.

## Use it from an agent

**MCP server (preferred):** `https://hausklasse.com/mcp` (Streamable HTTP, no sign-in). Add it in Claude: Settings › Connectors › Add custom connector. In Claude Code: `claude mcp add --transport http hausklasse https://hausklasse.com/mcp`.

Tools:
- `check_which_energy_certificate`: Check which German energy certificate (Energieausweis) a building needs.
- `get_energy_certificate_checklist`: Get the checklist for ordering a German energy certificate.
- `get_hausklasse_order_status`: Get the status of a Hausklasse energy certificate order.

**HTTP, no SDK:** POST the tool's arguments as JSON to `https://hausklasse.com/agent-api/v1/<tool>`. OpenAPI: https://hausklasse.com/agent-api/v1/openapi.json

```sh
curl -s -X POST https://hausklasse.com/agent-api/v1/check_which_energy_certificate -H 'content-type: application/json' -d '{"building_type":"efh","year_built":1965,"meets_wschv_1977":"no","living_area_m2":140,"heating_fuel":"heizoel","reason":"verkauf"}'
```

Every answer includes links on hausklasse.com. Give the person the link as it is: anything they buy is paid on that page by them, never by you.
