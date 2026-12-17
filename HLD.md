# High-level design: order follow-up

A generic design for confirmations, tracking updates and reminders after a sale.

## Generic pattern

```mermaid
flowchart LR
  A["New order"] --> B["Wait"] --> C["Re-read order"] --> D["Choose message"] --> E["Send and log"]
  F["Schedule"] --> G["Find due orders"] --> D
```

## System context

```mermaid
flowchart LR
  Shop["Shopify"] --> Flow["Follow-up workflows"]
  Flow --> WA["WhatsApp Business API"]
  Flow <--> Mail["Gmail"]
  Flow <--> AI["Claude"]
  Flow --> TG["Telegram alerts"]
  Flow --> ERP["Production suggestion workflow"]
```

## Components

| Component | Responsibility |
| --- | --- |
| Order confirmation, tracking and reminders | Chooses and sends the right message |
| Delayed new-order relay | Holds a new order before messaging |
| International e-mail and replies | E-mails in the customer's language and reads answers |
| Webhook registration utility | One-off setup of the new-order event |

## Flow 1: new order

```mermaid
flowchart TD
  A["New order event"] --> P["Request a production suggestion"]
  A --> B{"First time seen?"}
  B -->|"Yes"| C["Delay relay: wait, then call back"]
  C --> D["Re-read the order"]
  B -->|"Delayed callback or relay unavailable"| D
  D --> E{"Readable, eligible, not processed?"}
  E -->|"No"| F["Skip"]
  E -->|"Yes"| G["Pick message by contents, details and payment"]
  G --> H{"International with e-mail?"}
  H -->|"Yes"| I["Also run the e-mail flow"]
  H --> J["Send, or show the owner in test mode"]
  J -->|"Sent"| K["Add to chat history"]
  J -->|"Failed"| L["Alert staff"]
```

## Flow 2: scheduled updates and reminders

```mermaid
flowchart TD
  A["Schedule"] --> B["Fetch matching orders"]
  B --> C{"Due job"}
  C -->|"New tracking"| D["Tracking update"]
  C -->|"Details missing"| E["Details reminder"]
  C -->|"Payment outstanding"| F["Payment reminder"]
  D --> G{"Live mode?"}
  E --> G
  F --> G
  G -->|"Yes"| H["Send in batches and log"]
  G -->|"No"| I["Send owner a test list"]
```

## Flow 3: international e-mail

```mermaid
flowchart TD
  A["Request from order messaging"] --> B["Build localised e-mail and send"]
  B --> C["Tell staff it worked or failed"]
  R["Customer reply arrives"] --> D["Remove quoted text, find order"]
  D --> E["AI extracts the requested details"]
  E --> F{"Sender matches and details complete?"}
  F -->|"Yes"| G["Update order, thank customer, tell staff"]
  F -->|"No"| H["Staff answer by hand"]
```

## Design decisions

- **Test mode:** messages can be previewed by the owner before going live.
- **No repeats:** processed, tracking-sent and reminder-count markers limit messages.
- **Failure handling:** a failed confirmation alerts staff and the delay step has a fallback.
- **One-off utility:** registers the new-order event in the store and lists what is registered.
