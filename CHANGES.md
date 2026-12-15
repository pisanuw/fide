
2026-11-13 [decision] No US Chess ID for now (absent from FIDE lists); Render + in-memory index; Python/FastAPI; public with per-IP rate limit.
2026-11-13 [decision] Index only players rated in any list (800k of 1.95M); literal "rated or active" filter kept everyone.
2026-11-13 [code] Vertical slice: app/index.py, app/main.py, static/index.html, tests, render.yaml. Search ~0.3-30 ms.
2026-11-13 [decision] Exact whole-name match ranks first (2+ words, any order); Render free plan first, starter if OOM.
2026-11-13 [code] Partial FIDE id search: exact id first, then ids starting with the digits (3+ digits), by rating; bisect on sorted ids, ~0.1 ms.
2026-11-13 [doc] README links the live service at https://fide-lookup.hintwise.org.
2026-11-13 [code] Monthly refresh: refresh-fide.yml (3rd and 8th) runs scripts/fetch_fide.py, validates layout and count, commits players/YYYYMM to main.
2026-11-13 [decision] No keep-alive and no paid plan; free Render plan with idle cold starts is accepted.
2026-11-13 [decision] Drop the xml source list (service reads only txt); refresh fetches txt only. History not purged: saves 51 MB once, PR refs keep the blob on GitHub, needs force-push of main.
2026-11-13 [decision] Refresh moves to halflife (launchd, 3rd and 8th 09:17): GitHub runners time out connecting to ratings.fide.com. Workflow removed.
2026-11-13 [code] scripts/refresh_on_host.sh (dedicated clone on main, --check mode) and scripts/install_launchd.sh; tested end to end against a local bare remote.
2026-11-13 [code] UI: FIDE id links to ratings.fide.com/profile/<id>; "(N more entries match)" line. API: X-Total-Count and X-Total-Count-Exact headers (name counts capped at 1000, ~10-25 ms).
2026-11-13 [code] Search: exact two-word names by direct find, one pass for prefix/substring/count; 2-word queries ~2x faster, results identical (reference test).
2026-11-13 [code] For Chess TD: CORS for https://chesstd.hintwise.org (CORS_ORIGINS), limit up to 30, fed and born filters. Memory unchanged (~350 MB).
2026-11-13 [decision] CORS also allows http://localhost:5173 and :4173 (Chess TD dev); rate limit raised to 120/min per IP (venues share one NAT IP).
2026-11-13 [code] Rate limiter keyed on CF-Connecting-IP/True-Client-IP, not X-Forwarded-For (first entry was client-forgeable on Render: verified bypass). /api/whoami added.
2026-11-13 [note] Render did not apply render.yaml changes (RATE_LIMIT still 60 live): env vars and start command are set in the Render dashboard.
2026-11-14 [decision] US Chess ids from the 160 US Chess top-100 lists (owner authorized despite robots.txt Disallow), matched to FIDE by name + federation + sex + age-list birth year.
2026-11-14 [code] uschess_id field (null if unknown), digit search over FIDE and US Chess ids, /api/players/uschess/<id>, scripts/uschess_top100.py, data/uschess_fide.tsv.
2026-11-14 [code] Full fetch: 160 lists, 3633 US Chess players, 2068 matched (1797 exact name, 271 name subset e.g. middle names); 19 ambiguous, 45 no fit, 2 dropped. Memory unchanged.

2026-12-15 [code] UI: Born column (birth year from the existing birthday field, blank when unknown). API unchanged.

2026-12-15 [note] players/202612 committed manually: FIDE file dated 2026-12-14, after the 3rd/8th scheduled runs. Schedule left as is (owner decision).
