# Patch sources

A `patches-source` (and its `cli-source`) is a GitHub `owner/repo` or an `https://` `patches-bundle.json` URL (Codeberg, GitLab, any host). A list merges several bundles; later
entries win on duplicate patch names. All bundles below run on the Morphe CLI (`cli-source =
"MorpheApp/morphe-cli"`). The CLI has two flag profiles, `morphe-cli` and `adobo-cli`; see `cli-profile` in
[CONFIG.md](./CONFIG.md).

## Bundles used by the sample `config.toml`

| Repo | Used for |
| --- | --- |
| [`MorpheApp/morphe-patches`](https://github.com/MorpheApp/morphe-patches) | Default bundle: YouTube, YouTube Music, Reddit. Site: <https://morphe-patches.software> |
| [`jkennethcarino/adobo`](https://github.com/jkennethcarino/adobo) | Extra YouTube and Reddit patches |
| [`SysAdminDoc/hushfeed`](https://github.com/SysAdminDoc/hushfeed) | TikTok |
| [`rushiranpise/morphe-patches`](https://github.com/rushiranpise/morphe-patches) | Google Photos |
| [`dh6k/morphe-patches`](https://github.com/dh6k/morphe-patches) | Brave and universal patches |
| [kveld9 Patches](https://codeberg.org/kveld9/kveld-morphe-patches) (`patches-bundle.json` URL, `main` branch; Brave uses `dev`) | Cleanup patches (packaging, languages, PNG/WebP) for most apps |
| [kveld9 Extra](https://git.kvkdns.org/kveld9/kveld-extra-morphe-patches) (`patches-bundle.json` URL) | SD Maid (Unlock Pro) |
| [Dutch App Patches](https://gitlab.com/johninnld/nl-morphe-patches) (`patches-bundle.json` URL) | Google Maps (microG build), SoundCloud |
| [`skmedix/Neptune-Patches`](https://github.com/skmedix/Neptune-Patches) | Discord client mods |
| [`SysAdminDoc/HushGram`](https://github.com/SysAdminDoc/HushGram) | Instagram |
| [`SysAdminDoc/HushPinterest`](https://github.com/SysAdminDoc/HushPinterest) | Pinterest |
| [`jordanwoodson/lurk-morphe-patches`](https://github.com/jordanwoodson/lurk-morphe-patches) | Twitch |
| [`hyzor/hyzor-morphe-patches`](https://github.com/hyzor/hyzor-morphe-patches) | Chess.com |

## External bundles aggregator

[`brosssh/revanced-external-bundles`](https://github.com/brosssh/revanced-external-bundles) resolves a
patch jar through the community aggregator at <https://revanced-external-bundles.brosssh.com>:

```toml
patches-source = "brosssh/revanced-external-bundles"       # matched by the app's package id
patches-source = "external-bundles:revanced-patches"       # explicit bundle type
```

## Combining bundles

Each patch is applied from the bundle that lists it, so one app can mix bundles. Keep `patches` lists to
names that exist in at least one bundle:

```toml
[Discord]
patches-source = [
  "skmedix/Neptune-Patches",
  "https://codeberg.org/kveld9/kveld-morphe-patches/raw/branch/main/patches-bundle.json",
]
cli-source = "MorpheApp/morphe-cli"
exclusive = true
patches = ["Custom themes", "Shrink PNG Images"]
```

## Finding patches

- [Patch Explorer](https://patch-explorer.web.app/) - browse Morphe-supported apps and patches
- [Awesome for Morphe](https://github.com/nvbangg/awesome-for-morphe) - curated tools and bundles
- [Morphe patch releases](https://github.com/MorpheApp/morphe-patches/releases)
- The [generator](./generator.html) can list the patches of any bundle repo
