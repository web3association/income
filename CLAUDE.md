# Agent instructions

This repository uses GitHub `main` as the single source of truth for both GitBook and Mintlify:

- Edit canonical GitBook Markdown inside `income/` (GitBook reads `./income/` via `.gitbook.yaml`).
- Run `python3 scripts/sync_to_mintlify.py` to regenerate the matching Mintlify `.mdx` pages, `images/`, and `docs.json` at the repo root (Mintlify ignores `income/` via `.mintignore`).
- Open a pull request to `main`. Merging to `main` deploys both GitBook and Mintlify automatically.

Before writing or reviewing any page, read and follow:

- `.agents/skills/gitbook-style/SKILL.md`: the style, structure and template standard shared by GitBook and Mintlify.
- `.agents/skills/mintlify-spacing/SKILL.md`: how each rule is written in MDX.

Run both checks before pushing or reporting the work as finished:

```bash
python3 scripts/sync_to_mintlify.py --check
perl scripts/mintlify_check.pl --warn overview.mdx approaches related-resources
```
## Wording in GitBook and Mintlify resources

- Avoid "this resource" (or "the resource") in page content where possible. Write about the subject directly, for example "Where ancestral nationalism is recommended…" rather than "Where this resource recommends…". Existing uses don't need to be removed everywhere: change one only where a page is being edited anyway and the sentence reads better without it.

## Site names and links in resources (GitBook, GitHub and Mintlify)

These rules apply to every resource, whether it is edited in GitBook, in a GitHub repository or on a Mintlify site:

- Name Politics2 and Economy2 only on the "Connections to related resources" page. Everywhere else, call a resource by its own name, such as Law, Nationalism, Land, Money or Tax.
- Link only to subdomains of economy2.org, politics2.org and web3treasuries.org, and to docs.nationalism.io and docs.contributionism.io.
- Never link or name the Contributors or Contributor Funding resources (contributors.org), Web3 Economy (web3economy.io) or the old treasuries.io sites.
- Don't use Web3 contributor funding as an example. Superintelligence is likely to cut the value of labour sharply, so people will more often oversee work done by AI agents than do it themselves. Mention Web3 treasuries only where the subject truly depends on them.
- Don't make the case for proof of personhood at Web3 network level. Whether it can be built at scale and at reasonable cost is too uncertain.
