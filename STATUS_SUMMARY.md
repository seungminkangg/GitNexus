# STATUS_SUMMARY

## Current state
- Working branch: `rabbithole-v163`
- Base: upstream `v1.6.3`
- Live GitNexus serving on MacStudio remains untouched during this work.

## What changed
- Ported Rabbithole's editor-facing one-based line-number patch onto `v1.6.3` in:
  - `gitnexus/src/core/ingestion/parsing-processor.ts`
  - `gitnexus/src/core/ingestion/workers/parse-worker.ts`
- Added regression coverage in:
  - `gitnexus/test/integration/qualified-class-lookups.test.ts`

## Verification run
- Passed: `./node_modules/.bin/vitest run test/integration/qualified-class-lookups.test.ts`

## Live-service safety
- No cutover performed yet.
- Existing MacStudio GitNexus serve process remains as-is.
- This branch/worktree is prepared for next deployment/cutover step.

## Remaining blockers before deploy
- Confirm whether current live service should move from existing runtime to this `rabbithole-v163` worktree.
- Re-run broader targeted verification (at minimum GitNexus integration tests relevant to C#/parsing) with full deps if needed.
- Validate hosted repo/index path config and WAL state separately before production cutover.

## Next commands on MacStudio
```bash
cd ~/srcs/GitNexus-rabbithole-v163
git status
git log --oneline -1

# optional broader verification
export PATH="$HOME/.nvm/versions/node/v22.22.0/bin:/opt/homebrew/bin:/opt/homebrew/opt/node@22/bin:$PATH"
cd ~/srcs/GitNexus-rabbithole-v163/gitnexus
./node_modules/.bin/vitest run test/integration
```
