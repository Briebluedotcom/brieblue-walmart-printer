# The manifest — the contract between maker and printer

YAML, one per event order. The maker issues it; the printer consumes it.
Neither program reaches inside the other; this format is the whole
connection.

Rules that ride with the format:

- `design.locked` must be `true` — the printer refuses an unlocked design.
- Print counts are decided at design time, in the manifest — never
  improvised at staging.
- `totals.max_total` is a hard cap — the printer stops above it and
  places nothing.
- `payment.mode` is a field, not a fork in the code: `pay` (under
  preapproval) or `verify` (stop at checkout for the owner's review).
- A run is only "paid" with an order number captured; the `verification`
  block names what the run report must contain.

```yaml
event:
  name: "SAMA Holiday Market — test order"
  date: "2026-12-05"
design:
  version: "sama-v2"
  locked: true            # printer refuses an unlocked design
print:
  size: "4x6"
  finish: "matte"
  service: "1 Hour Photo"
pickup:
  store_number: 2404
  store_name: "San Antonio Supercenter #2404"
  address: "8500 Jones Maltsberger Rd, San Antonio, TX 78216"
items:
  - file: "sama-v2-igqr-full.jpg"
    label: "Full-page QR sign"
    quantity: 2
    unit_price: 0.18
  - file: "sama-v2-8.jpg"
    label: "$8 price card"
    quantity: 1
    unit_price: 0.18
totals:
  expected_subtotal: 0.54
  max_total: 1.00         # hard cap — printer stops above this
payment:
  mode: "pay"             # "pay" under preapproval, or "verify" (stop for Ed)
  method: "merchant_saved"  # card saved in the Walmart account
verification:
  store_must_match: true
  report: [confirmation_number, total_charged, ready_time, in_purchase_history]
```

The filled example above is the actual Nov 30, 2026 test order. A full
show order is the same shape with more items and the mode set per run.
