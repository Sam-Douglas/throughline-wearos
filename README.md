# throughline-wearos

Google's Wear OS and Google Play rules for watch apps and their tiles, as a
[throughline](https://github.com/rhodium-org/throughline) graph. A Wear OS app's own
graph borrows this standard and links its requirements to the rules, so you can
see which rules nothing in the app meets before release.

The standard covers:

- the Wear OS app quality checklist items that apply to apps and tiles, each
  with its checklist ID, such as `WO-V2`;
- other Google rules, each marked as enforced by Play or only recommended by
  Google;
- the checklist IDs that do not apply, such as the watch face rules, each with a
  reason.

It does not cover watch faces or complications. It holds nothing about any one
app.

Read the whole standard in [docs/standard.md](docs/standard.md).

## Use it

Add the standard as a source in your graph's `throughline.toml`, and pin a
numbered edition:

```toml
[[sources]]
namespace = "wearos"
url = "https://github.com/Sam-Douglas/throughline-wearos"
ref = "v1"
subdir = "idd/standard"
```

Then link your requirements to its items, and stamp each link:

```sh
tl link REQ-0007 wearos:CHK-0002 --type satisfies --stamp
```

When you move your pin to a newer edition, `tl check` flags each requirement
whose linked rule changed. The
[releases](https://github.com/Sam-Douglas/throughline-wearos/releases) list
what changed in each edition.

## What is in this repo

| Path | Holds |
|---|---|
| `idd/standard/` | The standard |
| `idd/standard-shape/` | The reasoning behind the standard's registers |
| `docs/standard.md` | The standard as a page, generated from the graph |
| `.github/workflows/` | The checks on each pull request, and the release on merge |
