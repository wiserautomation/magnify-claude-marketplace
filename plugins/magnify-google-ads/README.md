# Magnify for Claude

Evidence-backed Google Ads and Merchant Center intelligence in Claude, powered by the same Magnify remote MCP service used by other clients.

## What it does
- Roast, grade and audit Google Ads spend, conversions, campaign efficiency and account health where authorized read tools provide evidence.
- Investigate Shopping, PMax and Merchant Center feeds with available data.
- Write Search and PMax headlines and descriptions with the Magnify Ad Copy Skill, including dynamic keyword insertion headlines.
- Research keywords with real Keyword Planner volumes, group them by search intent and size the campaign structure to the budget and CPA.
- Turn wasted search terms into a few phrase-match negative patterns and shared negative keyword lists.
- Show what Magnify did for one account or a whole agency portfolio: money saved, money made and time saved, labelled as estimates, with a client-ready recap.
- Prepare supported changes for explicit preview and approval; execution is not automatic.

## Requirements
A Magnify account with a Google Ads account connected. Account reads are included. Applying changes through Magnify needs a paid Operator plan on that workspace. Tool availability varies by workspace, entitlements and server version.

## Install
From the Claude plugin directory, add **Magnify — Google Ads Intelligence**. In Claude Code you can also install it from this repository:

```
/plugin marketplace add wiserautomation/magnify-claude-marketplace
/plugin install magnify-google-ads@magnify-marketplace
```

## Getting started
Enable the `magnify` MCP connection and complete the OAuth sign-in and workspace authorization when Claude prompts. Start with “Roast my Google Ads”, “Roast my Google Ads, extra hot” “Find my top 3 money leaks” or “What did Magnify save and make for my clients this month?”. In Spanish: “Haz un roast de mi Google Ads” or “Roast extra picante de mi Google Ads”.

## Other AI models that write results
Claude does the analysis in most requests. Four Magnify tools pass your request to another AI model, not Claude, and that model writes the result you read:

| Tool | What the other model writes | Who runs it |
| --- | --- | --- |
| `ask_magnifai`, `reply_to_magnifai` | MagnifAI's answers, questions and proposed changes, used when you ask for MagnifAI by name | Google (Gemini) or OpenRouter |
| `generate_title_drafts` | Rewritten product titles | Google (Gemini) or OpenRouter, with OpenAI or Anthropic as backup |
| `roast_my_ads` | The roast text, unless Magnify uses its own templates | Google (Gemini) or OpenRouter, with OpenAI or Anthropic as backup |

OpenRouter is a routing service that passes the request to a company hosting an open model, such as gpt-oss (made by OpenAI) or GLM (made by Z.ai). Magnify (WISER MARKETING SRL) sends that provider your request and the Google Ads, Merchant Center or product data needed to answer it. If you saved your own AI provider key in Magnify, title drafts use that provider under your account. The [privacy policy](https://www.magnifyshopping.com/privacy) lists every provider.

**En español:** Claude hace el análisis en la mayoría de las peticiones. Cuatro herramientas de Magnify pasan tu petición a otro modelo de IA, que no es Claude, y ese modelo escribe el resultado que lees: las respuestas, preguntas y cambios propuestos de MagnifAI (`ask_magnifai` y `reply_to_magnifai`, cuando pides MagnifAI por su nombre), a través de Google (Gemini) u OpenRouter; y los títulos de producto reescritos (`generate_title_drafts`) y el texto del roast (`roast_my_ads`, salvo cuando Magnify usa sus propias plantillas), a través de Google (Gemini) u OpenRouter, con OpenAI o Anthropic como respaldo. OpenRouter es un servicio que reenvía la petición a una empresa que aloja un modelo abierto, como gpt-oss (creado por OpenAI) o GLM (creado por Z.ai). Magnify (WISER MARKETING SRL) envía a ese proveedor tu petición y los datos de Google Ads, Merchant Center o de producto necesarios para responderla. Si guardaste tu propia clave de un proveedor de IA en Magnify, los borradores de títulos usan ese proveedor con tu cuenta. La [política de privacidad](https://www.magnifyshopping.com/privacy) enumera todos los proveedores.

## What this plugin runs and sends
This plugin contains Skills, which are instruction text, and a reference to one remote MCP server: `https://mcp.magnifyshopping.com/mcp`, operated by WISER MARKETING SRL. It runs no local code, hooks or scripts, and it bundles no credentials.

When a Magnify tool runs, Claude sends that tool's inputs to the server: for example the workspace, date range, and, for `ask_magnifai`, your objective and the context needed to answer it. The server reads the Google Ads and Merchant Center data you authorized, and returns results to Claude. The plugin itself sends data nowhere else. For the four tools listed above, Magnify's server then sends your request to the AI provider named there. How Magnify processes and retains data on its own service is covered by the [privacy policy](https://www.magnifyshopping.com/privacy).

## Security
The plugin makes no privileged calls outside MCP and does not bypass per-store access controls. Never enter tokens into chat. A change only runs after the workspace owner approves its exact preview on the signed-in Magnify page, and a "yes" in chat is not approval.

## Troubleshooting
- **Sign-in does not start or the connection fails:** disconnect and reconnect `magnify` in Claude's connector settings, then complete sign-in in the browser.
- **No workspaces are listed:** sign in to [Magnify](https://magnifyshopping.com) with the same account and connect Google Ads there.
- **Results say syncing or unknown:** the first sync has not finished. Unknown is not zero, so try again later.
- **A change did not apply:** open the approval link and approve it in Magnify. If Magnify reports no paid access, ask Claude for your Operator access link.

Documentation: https://magnifyshopping.com/advertising-infrastructure
Privacy: https://www.magnifyshopping.com/privacy
Terms: https://www.magnifyshopping.com/terms
Support: https://www.magnifyshopping.com/support
