# DooRMaN.ai

**An open-source AI doorman for websites and storefronts, for people and their personal AI agents.**

🌐 [drmn.ai](https://drmn.ai) · 📚 [Documentation](https://drmn.ai/docs)

## What it does

DooRMaN.ai greets everyone at your website's door, visitors and their personal AI agents alike, and helps get their request solved.

- **Voice and text chat.** Visitors can talk to it by real-time voice (xAI and Deepgram Voice Agents) or in writing (any OpenAI-compatible chat provider).
- **Lead capture and human handoff.** When the assistant can't answer from the site or a visitor asks for a person, it captures their request and delivers it by email or webhook.
- **Personal agents, by protocol.** Personal AI agents can reach the same doorman over the Personal Agent Protocol (PACT) through `/.well-known/poppy.json`.
- **Order status for shoppers.** On WooCommerce and Shopify stores, a shopper can check an order by giving its order number and the email used to place it.
- **Works on any website and storefront.** Add it to WordPress/WooCommerce, Shopify, Wix, or any site with a single script tag. One deployment can answer for several sites.

## Repositories

| Repository | License | Description |
| --- | --- | --- |
| [drmn-ai/doorman-server](https://github.com/drmn-ai/doorman-server) | Apache-2.0 | The DooRMaN.ai server: an AI doorman for websites that answers people (chat and voice) and their personal agents. Deploys on Vercel. |
| [drmn-ai/wp-doorman-ai](https://github.com/drmn-ai/wp-doorman-ai) | GPL-2.0-or-later | WordPress and WooCommerce plugin for DooRMaN.ai: website chat, real-time voice (xAI and Deepgram), visitor requests / lead capture, WooCommerce catalog and order lookup, and Personal Agent Protocol support. |
| [drmn-ai/poppy-client](https://github.com/drmn-ai/poppy-client) | Apache-2.0 | Hosted test-agent identity for the Poppy / Personal Agent Protocol validator. Deploy on Vercel in a minute. |

## Learn more

- Website: [https://drmn.ai](https://drmn.ai)
- Docs: [https://drmn.ai/docs](https://drmn.ai/docs)
- WordPress install guide: [https://drmn.ai/docs/wordpress](https://drmn.ai/docs/wordpress)
- Latest WordPress plugin release: [![Latest release](https://img.shields.io/github/v/release/drmn-ai/wp-doorman-ai)](https://github.com/drmn-ai/wp-doorman-ai/releases/latest)

## Created by

DooRMaN.ai is created by **Arnaud Budkiewicz** ([@arnaudbud](https://github.com/arnaudbud)).
