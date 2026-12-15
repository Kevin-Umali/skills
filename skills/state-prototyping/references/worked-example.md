# Worked example: billing page

Invented, to show the method.

**Request:** "Prototype the billing page before we change it: a quieter plan card, a compact Save button, the card error inline." React, Vite and Tailwind with a token file. `BillingPage` calls `useBilling()` itself.

## States

| Area | State | Shows |
| --- | --- | --- |
| Page | `page-loading`, `page-error`, `page-default`, `page-no-invoices` | Load pending, failure with retry, normal, empty list |
| Card | `card-edit`, `card-saving`, `card-declined`, `card-saved` | Edit, submit pending, decline with draft kept, success |

## Test the card journey

Wire Save to `card-saving`. Give its transition to `card-saved` an `afterMs` of 1500. Leave the transition to `card-declined` untimed. Retry returns to `card-saving`.

Choose Declined in Next result before clicking Save. Confirm that Saving appears, the draft survives the decline and Retry succeeds without selecting another result.

## Build

- `state-prototyping init .state-prototype/billing --stack react --states states.json`.
- **Before** renders production `BillingPage`. `STUBS` maps `src/billing/useBilling.ts` to a fixture hook.
- **After:** `state-prototyping mirror` copies `Button.tsx` (shared: an `sm` size) and `BillingPage.tsx` (now the container, `hook: 'useBilling'`), and `--new` starts `BillingView.tsx` (the markup, taking a view model). The After frame renders `BillingView` with the fixture's view model.
- Classes come from the theme (`text-sm`, `bg-ink`), never raw values.

```js
// spec.js
export const values = [
  { area: 'card', selector: '#save-card', expected: { height: '36px', 'font-size': '14px', 'line-height': '20px' } },
  { area: 'card', selector: '#card-error', expected: { color: '#b42318' }, states: ['card-declined'], themes: ['light'] },
];
```

`state-prototyping verify .state-prototype/billing --mode values` first fails with `line-height 24px, expected 20px` (a raw size class kept the old line height); `text-sm` fixes it. After the user requests it, run `state-prototyping lock <dir> card`.

## Apply

The user approves applying the proposal and explicitly releases the lock.

`state-prototyping validate .state-prototype/billing` reports `Button.tsx` stale, so the production change is merged into the mirror. Moves: Button, then BillingView, then BillingPage; `main.tsx` is unchanged. Before drops its stub and renders the moved `BillingView` with the same view model as After. Parity shows one failure, a class lost in a merge, fixed in production. Then `mirror/` and the fixtures are deleted.

**Report:** all states at four widths and both themes, values and parity passing. Not verified: the payment provider and real network.
