---
name: gitbook-style
description: Standardised style, structure, metadata, typography and template conventions for all resources, whether published with GitBook or Mintlify. Use BEFORE creating, editing, porting or reviewing any GitBook page or change request (alongside gitbook-spacing) or any Mintlify .mdx page or branch (alongside mintlify-spacing).
---

# Resource style and structure standard (GitBook and Mintlify)

Follow these conventions across all resources whenever drafting, editing, porting or reviewing pages, in GitBook change requests and on Mintlify branches alike. Pair this with the `gitbook-spacing` skill for GitBook pages and the `mintlify-spacing` skill for Mintlify pages.

## 1. Page descriptions (GitBook metadata)

- **Leave blank (no description)** on the five standard structural pages:
  - `Overview`
  - `Foreword and disclaimers`
  - `Connections to related resources`
  - `Glossary`
  - `Sources and further reading`
- **Required on all other document pages:** Write a short, plain description ending with a full stop (`.`).

## 2. Headings and typography

- **Plain H2 headings throughout:** Use plain `heading-1` (Markdown `## Heading`) with no bold marks. Never bold H2 headings.
- **Straight quotes and apostrophes:** Always use straight apostrophes (`'`) and straight double quotes (`"`), never curly/smart quotes (`‘’“”`).
- **Dashes and hyphens:** Prefer commas or colons where natural; when a clause-break dash is needed, use an unspaced em-dash (`—`). Reserve hyphens (`-`) strictly for compound words and modifiers (such as `nation-state` or `self-determination`) — never use a spaced hyphen (` - `) as a dash.
- **Spelling and lists:** Use UK English (`organisation`, `labour`, `recognise`, `prioritise`, `modelling`) and omit the Oxford comma unless required for clarity.

## 3. Blank-line spacing

Follow `gitbook-spacing` on every touched page:
- Every blank line must be a truly empty paragraph (`{"object":"leaf","text":"","marks":[]}`), never a space, `&nbsp;`, `&#x20;` or zero-width character.
- Place **one** empty line before every H2 heading and before every standalone bold label or source title.
- Place **one** empty line straight after an H2 heading whenever the first block beneath it is a standalone bold label or source title (notably in `Sources and further reading`), and one empty line between each bold item.
- Never place two empty lines in a row, and never place an empty line at the start or end of a page.

## 4. Space structure and navigation

- **Optional groups:** `Background` and `Resources` are not required in every resource; include them only when they make sense for that topic.
- **Nesting:** Nesting sub-pages under document pages is fine whenever it improves clarity.
- **Emojis:** Leave existing emojis untouched in existing resources, and do not add emojis to new resources.

## 5. Standard page templates

### Overview
- Top banner image (no caption), followed by concise intro paragraphs.
- Two plain H2 headings: **`What is covered`** and **`What is not covered`**.
- Under `What is covered`, format each bullet with a bold group lead-in and colon:
  - `**Group name:** Brief summary of what that group covers.`

### Introduction group (when used)
- Standard sequence: `<Topic> at a glance`, `A simple worked example`, and `Common questions` (with an optional extra overview page only when needed).
- `Common questions` opens with a short intro paragraph, followed by an empty line and flat question H2 headings.

### Glossary (when used)
- Short intro paragraph → 2-column GitBook table (`Term` | `Meaning`) → brief closing paragraph linking to where key distinctions are explained in full.
- Not required for short, focused resources unless helpful.

### Sources and further reading (when used)
- Short intro paragraph → `Core reading` H2 followed by topical H2 headings.
- Under each H2, leave one empty line before the first bold source title (`**Title (Year), Author**`), followed immediately by its summary paragraph, then one empty line before the next bold source title.

### Connections to related resources (when used)
- Short intro paragraph, followed by umbrella H2 headings only for the groups that contain genuinely relevant sister resources:
  - **`Economy2`** (`Land`, `Money`, `Tax`, `Contributionism`)
  - **`Politics2`** (`Nationalism`, `Law`, `Identity`)
  - **`Web3 Treasuries`** (`Treasuries`, `Governance`, etc.)
- Omit any umbrella header that has no relevant resources to list.
- Under each header, use a bulleted list including a sister resource **only** if there is a concrete reason it is relevant to this topic and why the reader should read it as well, stated briefly.
- Close with the plain H2 **`Each case stands on its own`** and this standardised paragraph:
  > Evidence for one reform does not show that another is right. Each resource sets out its own reasoning, evidence and limitations, and each can be adopted without the others.

## 6. Site names, wording and cross-links

- Name `Politics2` and `Economy2` only on `Connections to related resources`; elsewhere call each resource by its own name.
- Link only to approved domains (`*.economy2.org`, `*.politics2.org`, `*.web3treasuries.org`, `docs.nationalism.io`, `docs.contributionism.io`), never to unpublished draft spaces or legacy domains (`treasuries.io`, `contributors.org`, `web3economy.io`).
- Avoid "this resource" / "the resource" in page prose where possible; write about the subject directly. Existing uses don't need to be removed everywhere: change one only where a page is being edited anyway and the sentence reads better without it.

## 7. Mintlify (the same rules, in MDX)

Every resource is mirrored from GitBook to Mintlify on the `mintlify` or `mintlify-migration` branch of its GitHub repository, and every rule above applies there unchanged. Load the `mintlify-spacing` skill for how each rule is written in MDX, and run its check before finishing or pushing:

```bash
perl ~/.agents/skills/mintlify-spacing/scripts/mintlify_check.pl --warn <changed .mdx files or folders>
```

- GitBook `main` is the source of truth. Change a page in GitBook first, then port the change to the Mintlify branch so both sites match.
- Descriptions go in the frontmatter `description:`, titles in `title:`; H2s are plain `## Heading`.
- Blank lines are truly empty, with an empty line before every H2 and standalone bold label. The visual gap comes from `section-spacing.css` / `section-spacing.js`, never from spacer markup.
- Same link and naming rules: approved domains only, no `app.gitbook.com` links, and Politics2 and Economy2 named only on `Connections to related resources`.
