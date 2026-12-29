# Events, revenue and refunds

Source: https://nevue.io/docs/events and https://nevue.io/for/developers

## From the browser

```js
window.nevue?.track("Signup", { properties: { plan: "pro" } });
window.nevue?.track("Purchase", { orderId: "1042", revenue: { amount: "49.90", currency: "USD" } });
```

- Event names are free to choose. Use one name for one thing, always with the same spelling.
- Properties are short values that describe the event, such as a plan or a category. Never personal data.
- Reports use the currency of the site. Amounts in other currencies are not converted and are reported as left out.

### Types for TypeScript

Save this as `nevue.d.ts` in the project, for example in `src/`:

```ts
// nevue.d.ts
export {};

interface EventOptions {
  properties?: Record<string, string | number | boolean>;
  revenue?: { amount: string; currency: string };
  orderId?: string | number;
}

declare global {
  interface Window {
    nevue?: { track(name: string, options?: EventOptions): void };
  }
}
```

### Events while the page loads

The script loads last. If an event is sent before that, put this in front of the script. Earlier calls wait until it is there:

```html
<script>
  window.nevue ??= { q: [], track(...call) { this.q.push(["track", call]); } };
</script>
```

## From a server

Use this when the server learns that a payment succeeded, for example in the handler of a payment webhook. Nevue has no direct connection to payment accounts.

The user creates a key under Account → API keys with the permission "Send events from a server", and saves it on the server as `NEVUE_KEY`. Sending events works on every plan.

```js
export async function countPurchase(order) {
  const res = await fetch("https://api.nevue.io/api/v1/events", {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${process.env.NEVUE_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      site_id: "YOUR-SITE-ID",
      name: "Purchase",
      url: "https://your-domain.com/checkout/done",
      order_id: order.id,
      ip: order.ip,
      user_agent: order.userAgent,
      revenue: { amount: order.total, currency: "USD" },
    }),
  });
  if (!res.ok) throw new Error(`Not counted: ${res.status} ${await res.text()}`);
}
```

- `ip` and `user_agent` are those of the buyer. They put the sale into the buyer's visit, with its source. Nevue does not store them. A webhook comes from the payment service, so its own address and User-Agent are the wrong ones: never send those.
- `url` is a page of the user's own site. An address on a domain that Nevue does not know for this site is refused with `403`.
- The same `order_id` counts once, so it is safe to send again. The page may report the same order too, with the same event name. The amount from the server is the one that counts.
- An event without a number of its own can carry an `event_id` of 8 to 64 characters. It makes a second try safe.
- `timestamp`, such as `2026-12-22T18:30:00Z`, is for an event from earlier. It may lie up to 72 hours back.
- Up to 50 events fit in one request, as `{ "events": [ … ] }`.

| Answer | Meaning |
| --- | --- |
| `202` | It arrived. Do not send it again. The body says `accepted`, `duplicates` or `dropped` |
| `400` | Not well formed. Nothing was stored |
| `403` | The address belongs to a domain that the site does not know |
| `503` | Nothing was stored. Send the same event again |

A failed call to Nevue must never stop the sale: catch the error, write it to the log, and go on.

## Refunds

A refund is an event of its own with a minus, best sent from the server:

- `name`: `Refund`
- `order_id`: the number of the refund, not of the order
- `revenue`: `{ "amount": "-49.90", "currency": "USD" }`

It lowers the revenue on the day of the refund. A refund that is sent days later has no visit to belong to and counts under "Direct".

## Which plan

Goals and events are on every plan. Revenue reports are on Growth, on Business and in the free trial.
