# brieblue-walmart-printer

Manifest in → verified, paid Walmart Photo order out.

The ordering half of Brieblue's two-program price-card pipeline. The other
half is [brieblue-price-card-maker](https://github.com/Briebluedotcom/brieblue-price-card-maker),
which designs the cards and issues the manifest this program consumes.
The two programs never reach inside each other — the **manifest is the
whole contract** (see `manifest-spec.md`). The umbrella write-up lives in
[brieblue-walmart-playbook](https://github.com/Briebluedotcom/brieblue-walmart-playbook).

Honest framing: Walmart Photo has no API, so this "program" is a scripted,
verified browser procedure an agent runs, with the manifest as its input
and a run report as its output. If Walmart changes its site, only this
program breaks.

**Status (Dec 1, 2026):** repo created from the approved two-program split
draft (Nov 30, 2026). The procedure is proven — two agent-placed, paid
orders: the Nov 30 test order (#200015721871301, $0.58) and the Dec 1 SAMA
order (#200015824963535, $1.75). The manifest validator is the next build
step.

## The fixed flow

1. Read + validate the manifest (files exist, counts, cap). The printer
   refuses an unlocked design.
2. Sign in on the **photo site itself** (photos3.walmart.com) and verify
   its header shows the account — never "Sign In" — BEFORE uploading.
   walmart.com sign-in does not carry over. Session behavior varies run
   to run — sometimes one sign-in carries through, sometimes the photo
   site asks again — so the header check happens every run.
3. Upload the manifest's files (per-file approval cards are expected).
4. Clear any leftover photos in the Prints Builder, then set quantities
   exactly per manifest.
5. Set the pickup store from the manifest; the account default WILL be
   wrong — change it, every time, and double-check before submitting.
6. Verify at checkout: items, size, finish, quantities, store, and
   total ≤ the manifest's `max_total`. Any mismatch → STOP, place
   nothing, report the difference.
7. Payment, per the manifest's mode:
   - `verify` — stop at checkout, send the owner the cart link; they
     review and pay.
   - `pay` — place the order under a preapproved cap with the saved card.
8. Report: order number, exact total, pickup store, ready time, and
   confirmation the order appears in the account's purchase history.
   **An order counts as paid only with its order number captured** —
   no number, no "paid."

## Failure rules (also scars)

- A declined upload approval poisons the run — restart fresh with only
  the correct file.
- Sign-in codes (email, then SMS) come from the owner; the first emailed
  code often never arrives — resend once, then ask.
- Never report an order as "staged" without saying whether it is in the
  owner's account, a guest cart, or not uploaded at all. A guest cart is
  invisible in the account, and its pickup-store selection does not
  persist.

## Layout (planned)

```
brieblue-walmart-printer/
  README.md
  LICENSE            — Apache-2.0
  PROCEDURE.md       — the step-by-step agent runbook (the flow above)
  manifest-spec.md   — the manifest format
  manifest.example.yaml
  validate_manifest.py — checks a manifest before a run starts
  examples/
    sama-test-2026-11-30/ — manifest + run report of the first paid order
```

## License

Apache-2.0. See [LICENSE](LICENSE).
