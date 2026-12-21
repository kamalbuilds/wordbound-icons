# WORDBOUND connector icons

Light and dark icons for the WORDBOUND `graph:connector` module in Atlassian Forge. Jira admin and Search load them straight from this repo through jsDelivr, pinned to one commit so the image the app shows never changes underneath it.

| File | Theme | Size | sha256 |
|---|---|---|---|
| `wordbound-light-256.png` | light UI (navy tile) | 256x256 RGBA, 5196 B | `93f75f197790f6db2b58d0b7ec23cf246d2ff7c1ccf78e08f1217f1d7adc090e` |
| `wordbound-dark-256.png` | dark UI (pale tile) | 256x256 RGBA, 5202 B | `698a45fdd478cad22884823a80e148a9f57457ce41c87167e56f52f3819c0a56` |

## URLs

```
https://cdn.jsdelivr.net/gh/<owner>/<repo>@<commit>/wordbound-light-256.png
https://cdn.jsdelivr.net/gh/<owner>/<repo>@<commit>/wordbound-dark-256.png
```

`<owner>/<repo>` is this repository and `<commit>` is the full 40-character SHA of the commit that added the PNGs.

## manifest.yml

Same two lines in the judge and Marketplace manifests:

```yaml
modules:
  graph:connector:
    - key: <existing connector key>
      icons:
        light: https://cdn.jsdelivr.net/gh/<owner>/<repo>@<commit>/wordbound-light-256.png
        dark: https://cdn.jsdelivr.net/gh/<owner>/<repo>@<commit>/wordbound-dark-256.png
```

The icon host is not declared under `permissions.external`, so the app keeps its Runs on Atlassian eligibility.

## Gate

```
node ~/wordbound-incoming/manifest-gate/manifest-gate.cjs icons <manifest.yml>
```

Exit 0 means each icon URL is `https:`, answers HTTP 200 with an `image/*` content-type, and serves a complete PNG: every chunk CRC matches and the pixel data inflates.
