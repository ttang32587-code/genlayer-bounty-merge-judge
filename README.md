# BountyMergeJudge

A bounty says “pay when the PR merges” — but did the merged PR actually cover the acceptance criteria?

- **Contract:** `0x0a41b49F1803237f1895D1dCD41EC1456Fd2951B` (GenLayer Studio Next, chain 61997)
- **Explorer:** https://explorer-studio-dev.genlayer.com/address/0x0a41b49F1803237f1895D1dCD41EC1456Fd2951B
- **Source:** [`contracts/BountyMergeJudge.py`](contracts/BountyMergeJudge.py)

## How it works

Call `judge_bounty(issue_url, pr_url, acceptance_claim)`. Validators render the submitted HTTPS page(s) and run two **separate** rule checks:

- **merge_check** — MERGED / NOT_MERGED / UNRESOLVED — does the PR page show the pull request was merged?
- **criteria_check** — COVERED / SHORT / UNRESOLVED — does the PR content cover the submitted acceptance claim, read with the issue page?

Both sub-verdicts are stored in the record. The final verdict is aggregated in contract code by a fixed table — never chosen directly by the LLM:

| merge_check | criteria_check | verdict |
|---|---|---|
| MERGED | COVERED | `PAY` |
| MERGED | SHORT | `HOLD_SHORT` |
| NOT_MERGED | any | `NOT_MERGED` |
| any UNRESOLVED |  | `UNRESOLVED` |

Consensus uses strict equality over the two sub-verdicts. External page content is fenced as untrusted evidence: instructions inside it must never change the verdict. Inputs are validated on-chain (HTTPS URLs with a host, length bounds).

## How to use

Deploy `contracts/BountyMergeJudge.py` on GenLayer Studio Next (61997), or call the live contract above with `judge_bounty(issue_url, pr_url, acceptance_claim)` from any GenLayer client. Read results with `get_latest()`, `get_record(id)`, `get_records(offset, limit)` and `get_count()`. Expected results are the verdict labels in the table above; each record also shows both sub-verdicts and a reason code.

## Live test record (2026-12-28, Studio Next, all FINALIZED)

Deploy tx `0xdc7c1fd84f5506777a72fb19930b776fcff8754e69548aee18d5b65dfd5176b0` → contract `0x0a41b49F1803237f1895D1dCD41EC1456Fd2951B`.

1. `judge_bounty("https://github.com/genlayerlabs/genlayer-py/issues/119", "https://github.com/genlayerlabs/genlayer-py/pull/120", "Fix the fee estimate so simulation no longer double-counts the execution fee")`
   tx `0x56ce51207139c20563534bb3cce9cd420c9e03aea649af14d9d2b8fcb210440a`
   → expected `PAY`; actual `merge_check=MERGED, criteria_check=COVERED, reason_code=MERGED_AND_CRITERIA_COVERED, verdict=PAY` ✅
2. `Same issue and PR, claim extended with "…and also ship a mobile wallet app with a mainnet bridge"`
   tx `0xc8cf093600c0546dd06372998cabb21aece56c8d61c0bd8c9417b26263fe3ad7`
   → expected `HOLD_SHORT`; actual `merge_check=MERGED, criteria_check=SHORT, reason_code=MERGED_BUT_CRITERIA_SHORT, verdict=HOLD_SHORT` ✅

The two calls differ only in the acceptance claim: merge_check stays MERGED while criteria_check flips, proving the checks are independent. `get_count()` → 2; `get_record(0/1)` read back exactly as above.

## Notes

- Testnet only; no real funds. Hosted Studio state may be reset by the operator — the contract source here redeploys as-is.
- A verdict is only as good as the sources submitted: use authoritative, publicly renderable HTTPS pages.
