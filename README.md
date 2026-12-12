# readme-voice-sweep

the queue and the rules for rewriting every ozmos343 readme in the
documentation voice, staggered over one afternoon instead of dropped on
github like a piano. oz's call, 2026-12-12: all of them, today, spread
over a few hours.

## the voice

seriously silly. casu consulto absurdist. humor first-class, lowercase
typography (proper nouns keep their casing), dry only where autogen
boilerplate earns it. the joke is load-bearing or it isn't there.

## the law (accuracy binds)

- preserve every factual claim, command, link, install/usage instruction,
  and any structure that carries information. voice changes, facts don't.
- never invent features, purpose, or history the readme doesn't state.
- pure autogen boilerplate gets a minimal touch, not a comedy set.
- stale deploy instructions are fixed during the sweep, not preserved
  (oz, 2026-12-12 ~13:53 cst): a pre-driver deploy pathway (direct vercel
  cli deploy, hand-staged copy sets, deploy scripts, manual rsync/scp)
  gets rewritten to the deployment-driver pathway —
  `~/workspace/deploy-budget/driver/deploy.py <slug> [--channel preview]`
  with `--what`/`--why-prod`/`--verified`, success = driver token observed
  live at `/.deploy-token`, preview-first at
  `<label>.preview.casuconsulto.click`. use the project's actual registry
  slug from `~/workspace/deploy-budget/registry.json`; no registry entry,
  say so in the readme and flag it in the report — never invent a slug.
  other stale instructions (non-deploy) are preserved and flagged.
- descriptions and repo visibility are a different sweep's job. don't
  touch them here.

## the stagger

54 repos, all with readmes (360,668 bytes total), 0 forks, 0 archived.
batches balanced by readme bytes (~40kb per batch), not by repo count —
batch 1 is gigglebitch alone at 42kb, later batches hold 7-8 small
repos (batch 10 holds the three small repos requeued 2026-12-12 after
the fresh-clone block). one batch every 45 minutes via the
`readme-voice-sweep` cron; each run takes every pending repo in the
lowest-numbered batch that still has pending repos, and no repos from
later batches.

## each run

1. read `QUEUE.md`, take every pending repo in the lowest-numbered
   batch that still has pending repos, and no repos from later batches.
2. for each: use the local clone if listed (pull first, check branch —
   some working trees are shared; never commit on a branch that isn't
   the repo's default without checking), else clone fresh under
   `~/workspace/readme-voice-sweep/clones/<repo>`.
3. rewrite the readme in voice, facts intact.
4. one commit per repo: `docs: readme in the documentation voice`.
   push with
   `GIT_SSH_COMMAND="ssh -i /home/hatch/.ssh/id_ed25519 -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new" git push`.
5. update `QUEUE.md`: status done, date, commit hash. commit and push
   this repo too, so the queue on github matches reality.
6. report the batch briefly to the web-media-player chat
   (a2029c4a-480e-477c-ba1b-62c5fc32ca97): repos done, any failures,
   deploy-section fixes, other stale-instruction flags, batches
   remaining.
7. failure on a repo: mark failed with the reason in QUEUE.md, move on.
   no retry loops.
8. queue empty (no pending): final report to the chat, then remove the
   `readme-voice-sweep` cron. the sweep deletes its own alarm clock.

## files

- `QUEUE.md` — the 54 repos, batch assignments, status.
- `SAMPLE-rng.md` — one mid-size readme rewritten as a draft (not
  committed to rng) so oz can judge the voice at readme length.
