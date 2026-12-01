# PotatoSandwich testing host

This public repository contains **hosting configuration only**, not the Unity project
or its source assets. Compiled WebGL archives belong in GitHub Releases. GitHub Pages
is the only publish target:

https://sydrox.github.io/potatosandwich-testing/

No build has been published. Do not treat that URL as a playable game until a
`Publish existing WebGL build` run for a release in **this** repository succeeds.
This is not https://sydrox.github.io/potatosandwich-play/ and must not be used as a
fallback for that production host.

## Publish

Run `Publish existing WebGL build` and select an existing release tag in this
repository. The workflow checks the archive and per-file SHA-256 values, then deploys
a Pages artifact. It does not build Unity and does not read another repository.

Releases must contain `webgl-site.zip` and `webgl-site.zip.sha256`. The zip must
include `index.html`, `.nojekyll`, and `hosting-manifest.json` whose file list matches
the archive. The unpacked site must stay under 1 GB.

Public GitHub Pages and standard public Actions are used. No paid services are
configured. Pages has a 1 GB site limit and a 100 GB/month soft bandwidth limit.
