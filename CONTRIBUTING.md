# Contributing

Thanks for helping make SaaS cheaper for everyone.

## Add a replacement (60 seconds)

1. Fork this repo.
2. Append a row to `index.json`:
   ```json
   {
     "saas": "Foo",
     "slug": "foo-replacement",
     "category": "crm-sales",
     "competitor_price": "$49/user/mo",
     "metercall_price_estimate": "~$0.01 per call",
     "metercall_url": "https://metercall.ai/built/foo-replacement/"
   }
   ```
3. Open a PR. That's it — CI regenerates the category indexes and the live site picks it up on the next build.

## Deeper contributions

- **Add a category** — edit `scripts/gen-awesome-repo.py` (upstream in metercall-site), add the bucket, re-run.
- **Improve docs** — the README has an auto-replaced top-50 table; edit the template in `gen-awesome-repo.py`.
- **Flag stale data** — vendor pricing moves; open an issue with the source link.

## Code of conduct

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Short version: be kind, stay on-topic, no spam, no vendor bashing beyond "they charge $X/seat and we charge $Y/call".
