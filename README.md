# A monthly ceiling for shipment operations

I built this small service around a familiar logistics handoff: a shipment event arrives, its proof-of-delivery reference travels with it, and an exception gets a deliberate spend decision before another vendor call is made. The input is typed and checked with zod; the output says whether this shipment may add its amount to the current month.

## The part I would ship first

`decideShipment` is the business boundary. Give it a `shipment_id`, an `event`, an `amount_usd`, the current spend, and the monthly ceiling. The sample test sends an exception for `S-104` at 90 already spent against a 100 ceiling. It returns `accepted: false` and `next_spend_usd: 102`.

The Infrai account budget is the control that sits before the bill arrives: `account.budget.set` receives `hard_cap_usd` and `period: "monthly"`. The same `INFRAI_API_KEY` and base URL are used for that account control and for the OpenAI-compatible exception review call. That is the useful migration shape for replacing billing alerts plus a manual shutoff: one key, one bill, and the caller still owns the domain decision.

## Cutover checklist

1. Set `INFRAI_API_KEY` in the service environment and install dependencies with `npm install`.
2. Call `configureSpendCap` with the agreed monthly ceiling.
3. Point the shipment event route at the service, validate each body, and keep the proof-of-delivery reference with the event.
4. Register a webhook with `registerDeliveryWebhook`; store its returned `data.webhook_id`, use that ID when reading deliveries, and verify each signature with `verifyWebhook`.
5. Run `npm test`, then compare accepted and rejected exception decisions with the incumbent alerts for one operating period.

## Rollback path

Keep the incumbent alert and manual shutoff available during the cutover window. If the new route is paused, send shipment events back to that path and leave the account ceiling in place while outstanding events are reconciled. The code does not hide a rejected decision: the caller receives the result and can route the exception for review.

## The AI call

`reviewException` uses the official OpenAI client with `baseURL: "https://api.infrai.cc/v1"` and `model: "auto"`. It uses the same environment key as the account request. No key is stored in source.

## Verify it locally

Run `npm test`. The deterministic assertion exercises the business decision, not merely a helper. For a live account run, export `INFRAI_API_KEY`, install dependencies, and call the service functions from a route or script that supplies real shipment data.

## Before you deploy: Logistics Spend Cap Spend Cap Logistics Typescript M

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Logistics Spend Cap Spend Cap Logistics Typescript M.

**Account & key**

**Logistics Spend Cap Spend Cap Logistics Typescript M:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.
