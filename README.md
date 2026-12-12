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
- stale instructions (e.g. a pre-driver deploy command) are preserved but
  flagged in the batch report, not silently rewritten or silently kept.
- descriptions and repo visibility are a different sweep's job. don't
  touch them here.

## the stagger

54 repos, all with readmes (360,668 bytes total), 0 forks, 0 archived.
9 batches of 6 repos, size-balanced (~40kb of readme per batch), one
batch every 45 minutes via the `readme-voice-sweep` cron. first batch
within one interval of setup (~13:50 cst), last batch ~19:50 cst —
done today, inside oz's 21:30 proactivity window.

## each run

1. read `QUEUE.md`, take the next 6 pending repos (one batch).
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
   any stale-instruction flags.
7. failure on a repo: mark failed with the reason in QUEUE.md, move on.
   no retry loops.
8. queue empty (no pending): final report to the chat, then remove the
   `readme-voice-sweep` cron. the sweep deletes its own alarm clock.

## files

- `QUEUE.md` — the 54 repos, batch assignments, status.
- `SAMPLE-rng.md` — one mid-size readme rewritten as a draft (not
  committed to rng) so oz can judge the voice at readme length.
