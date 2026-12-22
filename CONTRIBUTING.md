# Contributing to the guide

You can help by correcting a summary, improving an explanation, proposing a different rank or fixing a problem with the website. This repository maintains the [independent reading guide](https://alexcarterhq.github.io/crypto-notes-ranked/). The original research lives in [Anthropic’s repository](https://github.com/anthropics/crypto-notes).

## Suggest a change without editing code

[Open an issue](https://github.com/alexcarterhq/crypto-notes-ranked/issues/new). For a change to a research summary, include the original note ID, a link to the relevant section, the wording you would change and your proposed replacement. A paragraph or two is enough.

For example, a useful correction to a performance claim would say which processor was tested, whether the key was precomputed and which comparison the reported speedup used. Those details help readers tell whether the measurement applies to their own workload.

For a ranking change, name another entry you would rank above or below it and explain why. Consider how broadly the result would apply, which other results depend on it and whether the proposed method is practical. For a website bug, include the browser, screen size, steps to reproduce and expected behavior.

## Edit a note

The published page is [`index.html`](index.html). Open it directly in your browser to preview changes. For a small text correction, you can also use GitHub’s file editor to propose a pull request from a fork.

1. Find the original note ID. For [note 139](https://alexcarterhq.github.io/crypto-notes-ranked/#note-139), search the file for `id="note-139"`.
2. Edit the title inside `<h3>` or the first paragraph inside `.copy`. The first twelve entries also have a `.why` paragraph explaining their importance.
3. Keep the ID, permalink and original source title intact. Cite the precise source section for any changed claim. If you use a newer revision, link to that commit and explain what changed.
4. Keep the diff focused. The page embeds two fonts near the top. Avoid reformatting the entire file or changing the font data for a text edit.

### Editorial guidelines

- Explain the problem in everyday language, then give the main idea and the most important limitation.
- Keep the author’s claim distinct from your assessment. State the assumptions behind a conditional result. Distinguish a proof in a model from tests on hardware.
- For measurements, preserve the units, comparison baseline and conditions. For formal proofs, specify what the theorem covers.
- Write original summaries and link to the source. The guide’s scope excludes cryptanalysis and assessments of the hardness of cryptographic foundations.

### Changes to order, filters or coverage

The page uses the order of the `<article>` elements for its default ranking. When moving an entry, update the displayed ranks and their `aria-label` values for every affected entry. Keep each impact group together. The source IDs and links should remain stable.

The subject and impact selectors match `data-topic` and `data-band` exactly. Keep the visible subject in `.meta` consistent. Reading paths in `const paths` use numeric source IDs. Their order corresponds to the numbered values in the reading path selector.

When coverage changes, check the totals in the introduction, methodology, filter options, initial results count and README. Check that the list of omitted IDs and links to related entries still agree with the page.

## Submit a pull request

Fork this repository and create a branch from the latest `main`. For a local edit, clone your fork, then run the following commands from its root.

```sh
git switch -c clarify-note-139
# Edit and preview index.html before staging it.
git diff --check
git add -- index.html
git diff --cached
git commit -m "Clarify the scope of note 139"
git push -u origin clarify-note-139
```

[Open a pull request](https://github.com/alexcarterhq/crypto-notes-ranked/compare) against `alexcarterhq/crypto-notes-ranked:main`. Include the reason for the change, links supporting factual edits and the checks you ran. Screenshots help reviewers assess layout changes.

### Check your change

- **Text or sources** — Open the edited entry, compare its wording with the cited section and follow the source links.
- **Search or navigation** — Search for `#139`, open its title, then try a reading path, a filter, **Titles only** and **Reset**.
- **Layout** — Check a phone-width window and a desktop window. Use the keyboard to reach the links and controls.
- **Documentation** — Preview the Markdown and follow links to the files you changed.

The maintainer reviews and publishes changes from the protected `main` branch. Keep [`.nojekyll`](.nojekyll) empty so GitHub Pages serves the finished HTML directly.
