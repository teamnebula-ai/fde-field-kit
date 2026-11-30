# FDE field kit

Three short templates for running forward-deployed engineering as a working model, with real ownership,
instead of a new job title on old roles.

| File | Use it to |
|---|---|
| [`scorecard.md`](scorecard.md) | Score your current team on four checks before you hire or staff an engagement. |
| [`engagement-charter.md`](engagement-charter.md) | Agree, on one page, who owns what before engineers go on site. |
| [`two-week-plan.md`](two-week-plan.md) | Plan the first two weeks on site, day by day. |
| [`FDE-field-kit.pdf`](FDE-field-kit.pdf) | All three in one printable PDF. |

The idea comes from a public argument by Shyam Sankar, CTO of Palantir: forward-deployed engineering
fails when a company copies the title and skips the ownership. He made it in an interview on TBPN on
April 17, 2025. These templates are Team Nebula's own working notes. Palantir didn't write, review or
endorse them.

## How to use it

1. Copy the repo, or download the files you need.
2. Fill in the scorecard with the people who do the work, not their managers.
3. Fix any check that scored zero before you sign the charter.

## License

[CC BY 4.0](LICENSE). Use and adapt it; credit Team Nebula.

## Linear ticket guard for agents

The files under `.agents/hooks/`, with `.cursor/hooks.json`, `.claude/settings.json` and `.codex/hooks.json`, run a check before an AI agent opens a pull request in this repo. It applies only to the GitHub login listed in `.agents/hooks/linear-guard.json`; everyone else's sessions are unaffected. For that person, the PR description needs `Refs ENG-123` (or `Closes ENG-123`) on its own line. Where a Linear key is set up the issue is also looked up in Linear; elsewhere the line alone is enough. The files are copied from `teamnebula-ai/tmn-skills` (`hooks/install-linear-pr.py --vendor`): change them there, then copy again.
