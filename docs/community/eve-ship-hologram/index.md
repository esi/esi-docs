---
search:
  exclude: true

title: EVE Ship Hologram
type: resource
description: An open source library that draws EVE Online ships in 3D in the browser, with the pipeline that builds its files from CCP's client files.
maintainer:
  name: Mero Otichoda
  github: neocomdesk
---

# EVE Ship Hologram

EVE Ship Hologram draws EVE Online's ships in 3D in the browser with raw WebGL 2,
including paint, SKINs, decals, lights, engine glows, turrets and tactical mode
transformations. It has two parts:

- **Viewer:** a small TypeScript package with no runtime dependencies that draws a ship on a `<canvas>`.
- **Pipeline:** a build that downloads CCP's client files from CCP's public resource
  server and converts them into the files the viewer draws.

The repository ships none of CCP's files. Each developer builds and hosts their own
copy. The ship art belongs to CCP and is covered by the Content Creation Terms.

![A Dominix turning in the viewer](dominix.webp)

<div class="grid cards" markdown>

- [:octicons-mark-github-16: __GitHub__](https://github.com/neocomdesk/eve-ship-hologram){ .esi-card-link }
- [:octicons-browser-16: __Used in Neocom Desk__](https://neocomdesk.com){ .esi-card-link }

</div>
