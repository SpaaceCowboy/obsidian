---
type: note
tags: [fix]
service: "[[Roco SEO]]"
---
# SEO manual ledger timestamp validation

## Error

```text
Locator: getByRole('dialog').getByRole('heading', { name: 'Baseline and 30 / 60 / 90 days' })
Expected: visible
Error: element(s) not found
```

## Cause

- The manual-implementation form kept a max timestamp from its render time and used whole-second input precision. A valid timestamp entered after a fresh approval could fail native browser validation before any POST, leaving the form open. A separate browser fixture also expected the old generic timezone label rather than the actual UTC label.

## Fix

The input now accepts milliseconds and refreshes its maximum when edited. The server still rejects future timestamps and timestamps before approval; human attestation and exact approved values remain required. The E2E fixture asserts the explicit UTC label. Measurement tests assert the deployed disabled-until-mature button instead of trying to click it.

## Verify

- The full opportunity → proposal → review → approval → manual SANDBOX ledger flow passes.
- All four browser workflows, 187 unit tests and 35 isolated database tests pass on reconciled main.
- Code commit c9a854f is deployed; no fictional production ledger record was created to test this fix. See [[SEO Automation Ecosystem]].

Fixed on 2026-10-26

## Log

- 2026-10-26: Recorded the timestamp-input fix found while reconciling and deploying main.
