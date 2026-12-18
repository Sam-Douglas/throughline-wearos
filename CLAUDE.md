# throughline-wearos

A throughline standard of Wear OS and Google Play rules for watch apps and their
tiles. Wear OS app graphs borrow it by URL, a pinned tag and
`subdir = "idd/standard"`. It holds nothing about any one app.

- `idd/standard/` is the standard.
- `idd/standard-shape/` is the reasoning behind its registers.

## Writing graph items

- Each item is one focused statement in one or two short sentences.
- A rationale is at most one sentence.
- Run the `tl:wording` check on new or amended items before you hand them over.
- After any change to `idd/standard/`, ratifications included, run
  `tl -C idd/standard docs docs/standard.md` from the repo root. CI fails when
  `docs/standard.md` and the graph disagree.

## Working rules

- Only a person ratifies. Never ratify an item, and never sign for anyone.
- Never move or delete a tag. A correction is a new tag.
- CI tags editions: `.github/workflows/standard.yml` tags `main` with `vYYYY.MM.DD`
  after `tl -C idd/standard check --strict` passes. Do not tag by hand.
- Work on a branch, not `main`.
