# skill-guided-doc-writing

Agent skill for writing learner-facing and policy-style documents that are
clear, concrete, and easy to navigate.

It focuses on:

- organizing information around the reader's purpose
- making important actions and conclusions easy to find
- using examples and reasons when they prevent likely confusion
- applying emphasis and callouts only when they help
- removing unnecessary detail and repetition

## Canonical source

The **canonical source of truth** for this skill is the GitHub repository
`metyatech/skill-guided-doc-writing`.

If you want to change this skill, **edit this repository**, then reinstall or
sync it. Do **not** treat installed copies under agent skill directories as
the primary place to edit.

## Installation

```sh
npx skills add -g metyatech/skill-guided-doc-writing
```

Installed copies are **derived mirrors**, not the canonical authoring location.

## Usage

### Claude Code

```text
/guided-doc-writing
```

### Codex

```text
$guided-doc-writing
```

## When to use it

Use this skill when:

- drafting course documents, student notices, or internal guides
- revising a page that is difficult to scan or understand
- adding examples or reasons to guidance that readers may misapply
- improving structure in Markdown or MDX documents
- making a policy or instruction page understandable without extra chat
  explanation

## Core checks

Before marking a document complete, consider:

- [ ] The main point and reader actions are easy to find
- [ ] Headings and sections fit the content
- [ ] Examples and reasons are present where they prevent confusion
- [ ] Paragraphs and lists are readable in the target format
- [ ] Emphasis and callouts clarify rather than distract

## License

MIT
