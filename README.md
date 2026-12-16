# data-enrich-qa-agent — merged into ATLAS

This repository is retired. Its Wikidata exact-label enrichment engine was
merged on 2026-12-16 into the single home for both projects:

**https://github.com/hosamhosaam5-ops/atlas-worker**

The capability now lives in ATLAS Verify `enrich_company`
(`POST /v1/enrich/company`, 0.008 USDC per call via x402 on Base), with
source-attributed, explicitly unverified Wikidata data, no AI fallback, and
no CEO email/LinkedIn fields. See `docs/wikidata-enrichment-merge.md` in
atlas-worker for the merge record.

Do not deploy or use this repository; it is kept only as history and is
being archived.
