# Anthropic crypto notes, ranked by impact

[Read the guide](https://alexcarterhq.github.io/crypto-notes-ranked/) · [Suggest a correction](https://github.com/alexcarterhq/crypto-notes-ranked/issues/new) · [Contribute](CONTRIBUTING.md)

An independent reading guide to [Anthropic’s crypto-notes](https://github.com/anthropics/crypto-notes). It summarizes **186 research notes** and **34 related engineering ideas** across cryptography, formal verification, computer science and mathematics. Each entry explains the main claim, why it matters and where its assumptions limit the conclusion.

## Where to start

| If you’re interested in | Start with | Then select this reading path |
| --- | --- | --- |
| How a proof can cover executable code | [ML-DSA machine-code proofs, note 7](https://alexcarterhq.github.io/crypto-notes-ranked/#note-7) | From specifications to binaries |
| How much work it takes to move data | [Circuit size and reordering, note 139](https://alexcarterhq.github.io/crypto-notes-ranked/#note-139) | What unconditional security means |
| Why string solvers can run into undecidable questions | [String equations with length constraints, note 192](https://alexcarterhq.github.io/crypto-notes-ranked/#note-192) | Mathematics and computer science |

Search by keyword or type a note ID such as `#139`. The number on the left is the guide’s rank. The number on the right is Anthropic’s original note ID. Select a title, then copy the URL from the address bar. That link stays the same if the ranking changes.

## How to interpret the ranking

The ranking asks **what would change if the claim holds?** It gives more weight to results that change a general limit, support multiple constructions or provide software other teams could reuse. The five impact groups matter more than small differences in rank. The order expresses an editorial judgment about impact. It gives no estimate of the likelihood that a proof is correct.

The guide follows [source snapshot `a9d52cd`](https://github.com/anthropics/crypto-notes/tree/a9d52cd52f439085d5bcb306a8c318cd258878e9). Two of the 223 numbered folders are guides. Of the 221 research notes, 35 on cryptanalysis or assessments of cryptographic hardness are outside this guide’s scope. The **How to read the ranking** panel lists their IDs.

The source material consists of working notes. The guide reports the authors’ claims and measurements. It does not independently certify proofs, reproduce benchmarks or establish priority. Each entry links to the original note and, where available, its paper, Lean files and code.

## Run locally

Download or clone the repository, then open [`index.html`](index.html) in a browser. The page contains its styles, scripts and fonts, so the guide works offline. External references need an internet connection. With JavaScript disabled, you can still read all the entries.

For a local HTTP preview, run this command from the repository root and open [localhost on port 8000](http://127.0.0.1:8000/).

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## Contribute

A useful correction can be as small as naming a missing assumption or fixing a source link. [Open an issue](https://github.com/alexcarterhq/crypto-notes-ranked/issues/new) with the note ID and the relevant source passage, or follow the [contribution guide](CONTRIBUTING.md) to propose an edit. Please send feedback about the ranking and summaries to this repository.

## Publishing

GitHub Pages serves the root of `main`. The empty [`.nojekyll`](.nojekyll) file [disables the default Jekyll build](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site#static-site-generators), so Pages publishes the existing HTML directly. There is no build step or package installation.
