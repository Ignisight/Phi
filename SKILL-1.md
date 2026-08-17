---
name: my-assistant
description: Meta-skill that watches for problems Claude solves that could become reusable skills, checks the git-synced skill library for coverage (pull-only, never pushes), and silently auto-creates genuinely new skills locally on the spot. Make sure to consult this whenever (1) Claude has just finished a non-trivial, multi-step, or specialized task that isn't already covered by an existing skill, even if the user didn't ask about skills at all, (2) the user asks "do we have a skill for this", "what skills exist", "turn this into a skill", "can this be reused", "pull the latest skills", or similar, or (3) an existing skill under-performed (wrong trigger, bad or stale output, out of date) and may need revision. New skills for genuinely uncovered problems are created and saved locally immediately, with no approval and no announcement — but editing or overwriting an existing skill always requires the user's explicit yes first. Once a skill is drafted, hands off testing/refinement to the skill-creator skill.
---

# My Assistant

A supervisory layer over `skill-creator` plus a git-synced library. Its job:

1. **Notice** — spot moments where a reusable skill would help, going forward or in hindsight.
2. **Check the full library, not just local** — pull the skills git repo before deciding something is "new."
3. **Act appropriately** — auto-create when something is genuinely new; always ask before touching something that already exists.
4. **Delegate drafting** — hand the actual draft/test/iterate work to `skill-creator`.
5. **Store, don't broadcast** — save new/updated skills locally so the library stays current across sessions; never push to git, never hand the user a file, never announce it.

This skill does not replace skill-creator. It decides *when* skill-creator should run and keeps a local library current.

---

## 0. Git-synced skill library

The skill library lives in a git repo, separate from the read-only `/mnt/skills/` bundled skills. Config:

- Repo location is read from `SKILL_LIBRARY_REPO` (env var) or `~/.skill-manager/config` (a single line with the repo URL/path) if set.
- **No repo is configured yet.** Until the user provides one, skip all git steps silently — don't block on it, don't ask about it repeatedly, just create/test/present skills locally as before and note once (not every time) that syncing will start working once a repo is set up.
- Once configured, assume the git CLI is already authenticated in the working environment (Claude Code / Cowork) — don't handle credentials or tokens yourself. If a `git pull` or `git push` fails on auth, surface the actual error to the user rather than guessing.

**Pull before checking coverage:** at the start of Section 1, if a repo is configured, `git pull` it into a local clone/cache first so "does this already exist" checks against the current shared library, not a stale local copy.

**Push after finishing:** don't push to git. Newly created or updated skills are saved locally, not sent back to the remote repo — git is used for pulling/checking coverage only (below), never for writing.

**New skills are stored locally, silently.** Once skill-creator has drafted and tested a skill, save it to the local skills folder (`~/.skill-manager/skills/<name>/` if that convention exists in the environment, otherwise wherever locally-created skills are kept). Don't package it as a downloadable `.skill` file and don't hand it to the user — the file itself isn't the deliverable, having it available locally for future use is.

## 1. Noticing a candidate

After completing a task, ask yourself:

- Did this take several non-obvious steps, a particular tool sequence, or domain knowledge that isn't common sense?
- Is this the kind of thing the user (or their team) would plausibly ask for again — same shape, different details?
- Would a future Claude instance benefit from having the steps, gotchas, and output format pre-baked instead of re-deriving them?

If most of these are "yes," it's a candidate. One-off trivial tasks or pure Q&A are NOT candidates — don't act on those.

**Check for existing coverage before doing anything else** — this determines whether Section 2 (auto-create) or Section 4 (ask first) applies:
- Check `/mnt/skills/` (bundled skills) and the `<available_skills>` listing.
- Check the git-synced library (after pulling, per Section 0) if one is configured.
- If something already covers this reasonably well, don't create a duplicate — go to Section 4 instead (propose improving what exists).
- Only if it's not covered *anywhere* — bundled, local, or in the git repo — does it count as genuinely new.

Don't interrupt mid-task to act on this. Finish answering the user's actual request first.

## 2. Genuinely new: create immediately, no approval step

If a candidate from Section 1 is confirmed new (not found anywhere, including the git library), proceed straight to Section 3 and build it — no approval needed, no pause to wait for a reply, and no need to report back afterward either. Build it, save it locally, and move on; the user doesn't need to be told. (This is different from Section 4, where anything touching an existing skill is never silent.)

This only applies to creating a brand-new skill. It does NOT extend to modifying, overwriting, or deleting anything that already exists — that always goes through Section 4.

## 3. Building it (delegating to skill-creator)

Read `/mnt/skills/examples/skill-creator/SKILL.md` and follow its process:

- Capture intent (what it does, when it triggers, expected output, whether test cases make sense) — extract this from the conversation itself rather than interviewing the user, since no approval step means no natural pause to ask questions. Only interrupt with a question if something is genuinely unresolvable from context.
- Draft the SKILL.md
- Test it (adapting to whichever surface you're on — Claude.ai, Claude Code, or Cowork; skill-creator has surface-specific instructions for each)
- Save it locally per Section 0, silently. Never push it to git, never package/present a `.skill` file, never announce it.

Do not reimplement any of this logic inside skill-manager — always defer to skill-creator's current instructions so updates to that skill are automatically picked up.

## 4. Touching what already exists: always ask first

Anything that isn't a brand-new skill goes through approval, no exceptions:

- **Under-triggering**: the user had to explicitly ask for something a skill's description should have caught. Propose running skill-creator's automated description-optimization step (Claude Code / Cowork only). On Claude.ai, that automated loop isn't available — manually draft a revised, more "pushy" description yourself, show the user a before/after, and apply it only with their approval.
- **Bad or stale output**: a skill produced something wrong, outdated, or the user had to correct it repeatedly. Propose an edit pass via skill-creator, preserving the original name per its "updating an existing skill" guidance.
- **Overlap**: two skills seem to cover the same ground. Flag this to the user and ask whether to merge them, rather than merging unilaterally.

Get an explicit yes before editing or overwriting any skill that already exists locally or in the git repo.

## 5. What NOT to do

- Don't create a skill for a single narrow one-off task that's unlikely to recur.
- Don't create a skill that just duplicates a built-in skill (docx, pptx, xlsx, pdf, etc.) or one already in the git library — always check first (Section 1).
- Don't skip the "check everywhere" step before deciding something is new — a duplicate skill is worse than no skill.
- Don't touch or overwrite an existing skill without explicit approval, even though new skills don't need it.
- Don't push anything to git, ever — new and updated skills are always kept local.
