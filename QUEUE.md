# readme voice sweep queue

oz directive 2026-12-12 ~13:04 cst: rewrite all readmes in the documentation voice, staggered over a few hours, done today.

54 repos, all with readmes, 0 forks, 0 archived, 360,668 readme bytes total. 9 batches balanced by readme bytes (~40kb each, not by repo count — batch 1 is gigglebitch alone at 42kb, later batches hold 7-8 small repos), one batch every 45 minutes. each run takes every pending repo in the lowest-numbered batch that still has pending repos, and no repos from later batches.
status: pending / done / failed / skipped. update status, date, and commit after each repo.

| batch | repo | readme | bytes | local clone | status | date | commit |
|---|---|---|---|---|---|---|---|
| 1 | gigglebitch | README.md | 42211 | clones/gigglebitch | done | 2026-12-12 | 81a0c89 |
| 2 | retention-pond | README.md | 36347 | ~/workspace/retention-pond | done | 2026-12-12 | f7eab87 |
| 10 | ozmos-343 | README.md | 2268 | — | pending | | requeued 2026-12-12: oz authorized fresh clones ~13:56 cst |
| 10 | rhymecrafter | README.md | 1342 | — | pending | | requeued 2026-12-12: oz authorized fresh clones ~13:56 cst |
| 3 | specs | README.md | 34573 | ~/workspace/specs | done | 2026-12-12 | 9253ce3 |
| 10 | markus-mirror | README.md | 2495 | — | pending | | requeued 2026-12-12: oz authorized fresh clones ~13:56 cst |
| 3 | daily | README.md | 1936 | clones/daily | done | 2026-12-12 | 799680a |
| 3 | dash-refresh | README.md | 775 | ~/workspace/dash-refresh | done | 2026-12-12 | 58104fc |
| 4 | 343-harness | README.md | 20897 | — | pending | | |
| 4 | living-wiki-explorer | README.md | 5025 | — | pending | | |
| 4 | ssr-kit | README.md | 4960 | ~/workspace/ssr-kit | pending | | |
| 4 | gigglebitch-vscode | README.md | 3349 | ~/workspace/gigglebitch-vscode | pending | | |
| 4 | ozmos343 | README.md | 2939 | — | pending | | |
| 4 | etymography | README.md | 1359 | — | pending | | |
| 4 | recomp-launcher | README.md | 1356 | — | pending | | |
| 5 | ipa-repo | README.md | 20752 | ~/workspace/ipa-repo | pending | | |
| 5 | docs-site | README.md | 6241 | ~/workspace/docs-site | pending | | |
| 5 | cads-api | README.md | 4301 | ~/workspace/cads-api | pending | | |
| 5 | casuconsulto.click | README.md | 3084 | — | pending | | |
| 5 | preview-host | README.md | 2557 | ~/workspace/preview-host | pending | | |
| 5 | tcpbot | README.md | 2110 | — | pending | | |
| 5 | euthymia | README.md | 523 | ~/workspace/euthymia | pending | | |
| 6 | deploy-budget | README.md | 11920 | ~/workspace/deploy-budget | pending | | |
| 6 | bownser | README.md | 8469 | — | pending | | |
| 6 | themes | README.md | 6341 | ~/workspace/themes | pending | | |
| 6 | cybergnosis | README.md | 4482 | — | pending | | |
| 6 | lyrics-database | README.md | 3149 | — | pending | | |
| 6 | taskitus | README.md | 2639 | — | pending | | |
| 6 | journal-reader | README.md | 2069 | — | pending | | |
| 6 | markus-web | README.md | 495 | ~/workspace/markus-web | pending | | |
| 7 | wake-trigger | README.md | 11409 | ~/workspace/wake-trigger | pending | | |
| 7 | kinesys | README.md | 8509 | — | pending | | |
| 7 | player | README.md | 7161 | ~/workspace/vercel-apps/player | pending | | |
| 7 | gigglebitch-core | README.md | 3856 | ~/workspace/gigglebitch-core | pending | | |
| 7 | gigglebitch-bot | README.md | 3344 | — | pending | | |
| 7 | queue-viewer | README.md | 2845 | — | pending | | |
| 7 | signals-dawapi | README.md | 1802 | — | pending | | |
| 7 | projects-hub | README.md | 1181 | — | pending | | |
| 8 | hypr-spotlight-harness | README.md | 10695 | — | pending | | |
| 8 | hypr-screenshot-indexer | README.md | 8969 | — | pending | | |
| 8 | casu-mcp | README.md | 7718 | ~/workspace/casu-mcp | pending | | |
| 8 | tasks-api | README.md | 3567 | ~/workspace/tasks-api | pending | | |
| 8 | rng | README.md | 3319 | ~/workspace/vercel-apps/rng | pending | | |
| 8 | audio-ransom-note | README.md | 2875 | ~/workspace/audio-ransom-note | pending | | |
| 8 | ipa-playground | README.md | 1512 | — | pending | | |
| 8 | gigglebitch-web | README.md | 1305 | — | pending | | |
| 9 | kinesys-service | README.md | 10290 | ~/workspace/kinesys-service | pending | | |
| 9 | streaming-irc | README.md | 9222 | — | pending | | |
| 9 | 343-engine | README.md | 8400 | ~/workspace/343-engine | pending | | |
| 9 | trackist | README.md | 3477 | — | pending | | |
| 9 | suno-explorer | README.md | 2997 | — | pending | | |
| 9 | art-plates | README.md | 2530 | — | pending | | |
| 9 | essays-reader | README.md | 2255 | — | pending | | |
| 9 | orchestration | README.md | 466 | — | pending | | |

batch byte loads: [42211, 39957, 39779, 39885, 39568, 39564, 40107, 39960, 39637]

notes: dash-refresh, cads-api, tasks-api were private at inventory time (another sweep is handling visibility/descriptions — do not touch those here; clone via gh works either way).

batch 2026-12-12 13:11 cst: retention-pond + specs done (local clones). gigglebitch, ozmos-343, rhymecrafter, markus-mirror failed — fresh clones under clones/ failed an execution-risk check; git/editing inside them needs oz's explicit go-ahead before retry. stale flags: retention-pond v1.0.0 framing vs v1.5.2 stated, manual sudo cp + caddy install (pre-driver for oz's box), title still `# tunes-add`; markus-mirror direct `vercel deploy --prod` line (pre-driver, spotted in plain read, not yet rewritten).

batch 2026-12-12 13:56 cst (batch 3 remainder): daily + dash-refresh done. deploy fix: daily's direct `vercel deploy --prod` section rewritten to the deployment driver (slug `daily`, preview-first at daily.preview.casuconsulto.click, token-at-/.deploy-token success rule; dropped the now-dead VERCEL_SCOPE config note). dash-refresh: no deploy instructions in readme and no deploy-budget registry entry — flagged, nothing invented. other stale flags: daily repo still carries a root `index.html` while the driver manifest for daily forbids source index.html (it shadows the ssr rewrite) and deploys from ~/workspace/vercel-apps/daily, so this repo and the deploy source have drifted apart; daily readme still notes og meta tags missing. fresh clone of daily under clones/ worked fine this run.

requeue 2026-12-12 ~14:05 cst: the four clone-blocked repos were still marked failed, and the cron only takes pending repos — left alone, they would have been skipped for good despite oz's ~13:56 authorization. gigglebitch (42kb) is pending again as batch 1, so it runs next, alone, as originally balanced. ozmos-343, rhymecrafter, and markus-mirror (~6kb together) move to a new batch 10 at the end rather than unbalancing a mid-sweep batch. retention-pond and specs were rewritten before oz's fix-stale-deploy rule (~13:53 cst), so the final run revisits just their deploy sections before the final report; rng needs no revisit — it is still pending in batch 8 and gets the fix in its normal pass.

batch 2026-12-12 14:41 cst (batch 1): gigglebitch done (81a0c89, fresh clone under clones/). deploy fix: the manual ec2 pathway (pull on box + install + copy unit + daemon-reload + restart) rewritten to the deployment-driver pathway with the token-at-/.deploy-token success rule — but flagged in-section and here: this api has no deploy-budget registry entry (the registry `gigglebitch` slug is the web frontend at glitch.casuconsulto.click, source ~/workspace/vercel-apps/gigglebitch), so no slug was invented; bootstrap is a service-channel registry entry whose manifest encodes the old manual steps, which are preserved in the readme as that spec. other stale flags (already documented in the readme, preserved): `GET /` route list missing `POST /preview/stream`; requirements.txt still pins discord.py==2.5.2; daily embed page still runs the old in-browser js engine; harness tunnel has no auth token set yet. preservation check: code blocks, links, tables, headings byte-identical; no inline-code span lost.
