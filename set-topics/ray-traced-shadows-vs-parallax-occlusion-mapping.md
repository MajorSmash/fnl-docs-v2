---
doc_type: SET_TOPIC
title: "RAY TRACED SHADOWS vs PARALLAX OCCLUSION MAPPING"
date: 2026-11-18
source_url: "https://discord.com/channels/850913821240983553/850924735630278705/1572648050047058073"
author: "Andras Ketzer"
source_channel: "bugs"
admitted_by: "reviewer-capture:722009818113638480"
scope: LIVE2
version_min: null
version_max: null
media_urls: []
---

Ninja optionally uses `Parallax Occlusion Mapping` (POM) to imitate surface imprintings. This technique also pushes pixel depth value of tracks and footprints under the mesh surface. As a result, the mesh surface casts shadow on the imprintings (footsteps, wheeltracks are dark) - if Ray Traced Shadows are enabled. Visually, it is a glitch: all surface imprintings are dark.
- Glitch examples: (1) [Discord](https://discord.com/channels/850913821240983553/850913821827792940/1565452993636212866), (2) [Discord](https://discord.com/channels/850913821240983553/1319655034803458069/1572646349269241906)
- **Solution-1:** switch off RayTraced Shadows at `Edit /Project Settings /Engine /Rendering /DirectLighting /RayTraced Shadows = False`
- **Solution-1:** switch off Parallax Occulsion Mapping / PixelDepthOffset in the Output Material
