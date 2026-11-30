---
doc_type: SET_TOPIC
title: "VISUALIZING VOLUMES IN EDITOR - WHILE OFF GAME"
date: 2026-11-30
source_url: "https://discord.com/channels/850913821240983553/1319655034803458069/1576850854282137651"
author: "Andras Ketzer"
source_channel: "▪️basic-support"
admitted_by: "reviewer-capture:722009818113638480"
scope: LIVE2
version_min: null
version_max: null
media_urls: []
---

- HVOL, FVOL, CVOL and SVOL are the supported volumes in LIVE-2 - and they work well in editor (off game) - in case *there is data* to visualize
- SIM: ninja is primarly a non-editor sim tool, that generates simulation data in-game: it does not run in-editor - so there is no data to visualize in-editor
- PASSIVE SETUPS: there are passive setups in the ninja project (e.g. `Fog_Mist_PASSIVE.umap`), that do *not* use simulated data, and therefore, can be visualized in-editor
- EDITOR MODE: there is an experimental mode in ninja LIVE-2, called "Editor Mode" - see `LiveComponent /LiveEditorTools /EditorModeOn` . This mode *attempts* to run LiveComponent Functions in Editor. Do we see anything? It depends on the INPUT type. For example, particles are managed by niagara - which runs fine in-editor - so using particles as simulation input results a visible output in-editor. See particle based fire setups on `Fire_Smoke_Explosive.umap` level, or particle input driven water setups on `Water_Dense` levels. On the other hand, detecting Physics Bodies and tracking Skeletal Mesh bones is managed by blueprint functions, which do NOT work in-editor, so we will not see visible output in-editor / only in-game.
