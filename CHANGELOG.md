# Changelog

## 1.1.0 (2026-12-08)

- Fit scoring now has cutoffs: 7 or more out of 10 is high, and a 0 on Definability or Error tolerance is a red flag. Phase 1 adds a table from the fit grid to the Checkpoint 1 answer, and from both checkpoints to the route.
- Worked example fixed: v5 missed the Tier 1 bar on the held-out set, so it was not promoted; v6 meets it. The held-out set is now large enough to measure a 98% target.
- Starting fresh now creates `PLAYBOOK.md` right away with a proposed slug, instead of waiting for the user to pick one.
- Quick verdict and stakeholder brief have firm length limits (600 and about 400 words).
- Attribution made precise: the process is summarized from Anthropic's article; MIT covers this project's own additions.
- README: ChatGPT on the web and mobile needs a plugin from the ChatGPT plugin directory (not listed yet).
- Evals moved to `evals/agents-playbook/` (the eval runner refuses eval folders inside `skills/`), expanded from 4 to 7 cases with trigger and no-trigger checks, and rerun three times per arm. Results are in the README.

## 1.0.0 (2026-12-08)

- First release.
