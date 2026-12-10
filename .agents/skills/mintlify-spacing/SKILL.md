---
name: mintlify-spacing
description: Applies the GitBook style and spacing rules to Mintlify (.mdx) resource pages and checks them with a script. Use BEFORE creating, editing, porting or reviewing any Mintlify page or branch (alongside gitbook-style), and again before reporting the work as finished or pushing it.
---

# Mintlify spacing and style check

The resources are written in GitBook first and mirrored to Mintlify on a `mintlify` or `mintlify-migration` branch of the same GitHub repository. Every rule in the `gitbook-style` skill applies to the Mintlify pages too, and so do the site-name, link and wording rules in the global agent instructions. This skill says how each rule looks in MDX and how to check it.

A Mintlify change is not finished, and must not be pushed, until the check passes on every page it touches:

```bash
perl ~/.agents/skills/mintlify-spacing/scripts/mintlify_check.pl --warn <changed .mdx files or folders>
```

Inside a resource repository, the Mintlify branch carries the same script at `.agents/skills/mintlify-spacing/scripts/mintlify_check.pl`. Errors set exit status 1. `--warn` adds advisory warnings (spaced hyphens, "this resource").

## How the GitBook rules map to MDX

- **Title and description:** the title goes in frontmatter (`title: "…"`), never as a `#` heading in the body. The GitBook page description goes in `description: "…"` on one line, ending with a full stop. The five structural pages (`Overview`, `Foreword and disclaimers`, `Connections to related resources`, `Glossary`, `Sources and further reading`) take no description. Navigation link stubs (frontmatter with `url:`) need none.
- **Headings:** plain `## Heading`, never `## **Heading**`.
- **Blank lines:** every blank line is truly empty: no spaces, tabs, `&nbsp;`, `&#x20;`, zero-width characters or `<br />` spacers. Leave at least one empty line before every `##` heading and every standalone bold label or source title (`**Title (Year), Author**`). One empty line after the frontmatter, none at the end of the page. The visual gap before headings comes from `section-spacing.css` and `section-spacing.js`, listed in `docs.json`: keep both files and never add spacer markup instead.
- **Typography:** straight quotes and apostrophes, unspaced em-dash for clause breaks, hyphens only inside compound words, UK English, no Oxford comma unless needed.
- **Links:** pages in the same resource use root-relative routes with no extension (`/group/page`). Other resources use their live sites only: `*.economy2.org`, `*.politics2.org`, `*.web3treasuries.org`, `docs.nationalism.io`, `docs.contributionism.io`. Never `app.gitbook.com`, `*.treasuries.io`, `contributors.org` or `web3economy.io`.
- **GitBook blocks:** images become `<img src="/images/…" />` with the inline centring style already used on the branch; hints become `<Note>`, `<Tip>`, `<Warning>` or `<Info>`; `{% embed %}` becomes a plain link; content-ref cards become `<Card>` / `<Columns>` as already used on the branch. No `{%` or `.gitbook/assets` may remain. Escape or avoid bare `<` and `{` in prose, since MDX parses them.

## Porting GitBook changes to Mintlify

GitBook `main` is the source of truth. To carry its changes across:

1. Find the commits on `main` after the merge base with the Mintlify branch.
2. For each changed `.md` page, convert both the merge-base version and the new version to MDX in the same way (frontmatter title and description, root-relative links, live-site hosts), then three-way merge the new version into the existing `.mdx` page (`git merge-file`). This keeps Mintlify-only fixes such as images and cards.
3. Where they conflict, take GitBook's wording and keep Mintlify's markup.
4. Added, removed or moved pages also need `docs.json` navigation updated to match `SUMMARY.md`.
5. Run the check above, confirm that internal routes resolve to `.mdx` files and that cross-site links return 200, then push the Mintlify branch: Mintlify deploys from it.
