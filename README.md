# Order follow-up

General overview of an n8n automation built for a made-to-order fashion retailer. Workflow files and business details are private.

**[High-level design and flow diagrams](HLD.md)**

## The commercial task

Every new order needs a confirmation, measurements and shipping updates. International customers need them by e-mail and in their own language.

## What the automation does

- Sends order confirmations, tracking details and reminders on WhatsApp
- Gives the customer time to send measurements before asking
- E-mails international customers, and uses AI to pick measurements out of their replies

## Where people stay in control

The team is told in Telegram when something needs a person.

## Tools

n8n, Claude API, Shopify, WhatsApp Business API, Gmail, Telegram

---
Part of [my AI Forward Deployed Engineer profile](https://github.com/Musawer-Najmi).
