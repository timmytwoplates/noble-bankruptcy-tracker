# HANDOFF: Noble Chapter 11 tracker

## 1. Purpose
A public, plain-English tracker for the Noble Supply & Logistics, LLC, et al. Chapter 11 case (Case No. 26-11369-CTG, D. Del., Judge Goldblatt). It is one self-contained HTML page (`index.html`) with the data embedded as JSON, published as a Claude Artifact and via GitHub Pages.

- Artifact: https://claude.ai/artifact/RaqHPDAYZi1WphWkDnFSge (private; updated in place)
- Repo: https://github.com/timmytwoplates/noble-bankruptcy-tracker
- Docket source: https://veritaglobal.net/noble/document/list/6618 (public, no login)

## 2. Current status (2026-12-17)
- Docket loaded through #571 (Dec 16), with summaries for every entry.
- Briggs (Noble IQ) sale CLOSED Dec 11 (Docket #557) after a Dec 11 APA amendment cut the cash price to $5,460,362.00 from $6,230,147.90, with no reason stated. The amendment added FBI, Secret Service and Canadian DND contracts and dropped the Mountain Horse / Pine Bluff Arsenal PO (#556).
- Final cash collateral order entered Dec 16 by agreement with the Committee (#568; Dec 10 objection deadline confirmed at #563). Its 13-week budget runs to Mar 12, 2027: $39.2M receipts, $15.5M disbursements, $29.3M swept to the term lenders (owed about $134.3M). New milestones: conditional approval of a combined disclosure statement and plan by Jan 25, 2027; confirmation by Mar 31, 2027. Challenge deadline Feb 1, 2027.
- Booth.com (noble.com domain) sale approved Dec 15 (#566). Connect Distributors' $250,000 purchase of the NASA SEWP VI contract: proposed order filed, objections due Dec 30 (#571).
- Dec 17 omnibus hearing cancelled (#564). Lease rejections granted (#565). Lease decision deadline extension to Mar 29, 2027 requested (#554, hearing Jan 21). Raymond Leasing cure objection ($12,861.49 vs $4,544.90; #553).
- No plan or disclosure statement filed through #571.
- Published as artifact version 1797521244-8e8f.

## 3. Next steps
- Watch for a combined disclosure statement and plan (conditional approval milestone Jan 25, 2027).
- Watch for sale orders for WG Henschen, Peerless, Wright Tool, Proponent Defense, DarkPulse and RBA, and entry of the Connect Distributors order after Dec 30.
- Watch for a Debtor response on the Mountain Horse (#525) and Raymond (#553) cure objections.
- Jan 21, 2027 hearing: interim fee applications (#538, #539, #542 to #546) and the lease extension motion (#554).
- Outcome of the District Court stay of the ~$8.46M DLA payment (Committee reservation, Docket #456) is still not in the bankruptcy docket.
- No November MORs filed yet; parse them when they appear.

## 4. Architecture and key files
- `data/*.json`: the source data. `scripts/build_bundle.py` (`FILES` dict) assembles them; `scripts/build_standalone.py` injects them into `template/dashboard_template.html` and writes `index.html`.
- Rebuild: `python scripts/build_standalone.py` (run without `-I`; it imports a sibling module).
- `scripts/refresh_docket.py`: mechanical docket refresh with no AI. Runs daily in the GitHub Action (`refresh.yml`); the Windows dev machine hits a TLS error, so use `gh workflow run refresh.yml`, then `git pull`.
- Verita returns 403 to curl and scripts from this machine. Do not spoof headers. In a desktop session, use the built-in browser pane on the docket page and read PDFs in-page (pdf.js from cdnjs, same-origin fetch).
- A daily cloud routine (`trig_012VfozJxhxg2iPhgGLDYyiJ`) writes AI summaries and republishes the artifact on its own (its last publish before this one was Nov 26; it added health entries through Nov 24, now merged here). Before publishing from a local session: read the artifact, check what it added (health entries are near the end of the data blob), merge, then `publish_files` with the live `base_version`.
- Docket entries in `data/docket_entries.json` are ascending by docket number; the Action rewrites them without summaries, so overlay summaries onto its records rather than replacing the file.
- `UPDATE_PLAYBOOK.md` has the routine's update steps.

## 5. Decisions and rationale
- Money is stored as whole USD in the JSON; the page formats it.
- Every claim links to a docket PDF via `citeHtml()`. PDF URLs come from `docket_entries.json`; never hand-type them.
- Bidder names are as printed in the notices. Backup bidder is "Forward Readiness, LLC". Hale Capital Partners LLC was the third qualified Noble IQ bidder (Docket #459).
- Briggs price: the Notice of Auction Results prints $6,284,541; the APA and banker declaration say $6,284,451; the approved order says $6,230,147.90.
- Government-contract flags in the by-unit table are our reading of the cure schedule (Docket #252-1) and of contract-number formats in the APA schedule; they are not statements in the filings.
- The Nov 16 sale hearing is shown as cancelled because the Briggs order was entered Nov 14 and the cash collateral matter resolved on a certification of counsel.

## 6. Data, integrations and environment
- No secrets or env vars are needed to build. GitHub Actions workflow: `refresh.yml` (docket refresh, no AI).
- Tools used locally: Python 3, `pdftotext`/`pdfdetach` (poppler/xpdf), `gh`.

## 7. Gotchas and open questions
- Verita's Cloudflare check now loops in the built-in browser pane, and the GitHub Action refresh has failed with HTTP 403 every day since at least Dec 14. On Dec 17 the docket loaded only in Claude in Chrome (the user's own Chrome), which passed the check without a click. Its javascript tool truncates output at about 1,000 characters, so read text in slices.
- `publish_files` in a scheduled desktop session can only attach files from the session's own folder: copy `index.html` there first (verify the sha256 matches), then publish.
- Verita lists a filing hours after it hits the court's docket.
- `pdftotext -layout` wraps table cells; read the page image when a name is ambiguous.
- The $266M versus $1B+ False Claims Act figure on the DOJ & FCA tab has not been reconciled.
- MOR cash figures (main form, bank schedule, balance sheet) do not reconcile in the filings; notes flag this.
- #516 (Independent Suppliers Group letter) is a scan with no text layer.

## 8. Change log
- 2026-12-17: Scheduled run (re-run in Claude in Chrome after the pane hit a Cloudflare loop). Added #540 to #571: Briggs APA amendment and closing, final cash collateral order with plan milestones, Booth.com sale order, Connect Distributors APA, interim fee applications, lease motions. Updated sale results, milestones, calendar; added a health entry. Published artifact 1797521244-8e8f.
- 2026-12-08: Scheduled run. Added #528 to #539 (Dec 7 fee applications, certificates of no objection, Mountain Horse pro hac vice motions) and calendar entries for the Dec 28 fee objection deadline and the Jan 21, 2027 interim fee hearing. No health entry (nothing material changed). Published artifact 1796731600-d5c8.
- 2026-12-04: Scheduled run. Added #525 to #527 (Mountain Horse cure objection, appearance, certificate of service), a sale open item and a health entry. Published artifact 1796399821-5371.
- 2026-12-03: Catch-up through #524. Merged the Action's docket refresh and the routine's Nov 12 to 24 health entries. Updated sale results (approved Briggs sale, APA contract schedule, five Nov 24 buyers, third bidder), milestones, calendar, DLA stay note, October MORs, creditor note. MOR picker now shows the month.
- 2026-11-11: Added auction results and federal-contract section (`sale_results.json`, Sale Process tab). Merged the routine's Nov 11 update (docket through #453). Fixed the backup bidder name.
- 2026-11-06 to 11-10: Routine published the Notice of Auction Results update; added hearing and deadline calendar, 90-day vendor payments, breakeven and cause-of-filing analyses (earlier sessions).
