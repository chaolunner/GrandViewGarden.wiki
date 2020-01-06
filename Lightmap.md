[Precomputed Realtime GI (Global Illumination)](https://learn.unity.com/tutorial/precomputed-realtime-gi-global-illumination#)
---

- Generate Lightmap UVs

  The model of baking lightmap needs uv2, so if you don't add uv2 to your model, you need to turn Generate Lightmap UVs on

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/GenerateLightmapUVs.png]]

- Scale In Lightmap

  In order to minimize the number of lightmap textures, you can adjust Scale In Lightmap, default = 1

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/ScaleInLightmap.png]]

- Lightmap Resolution

  Often your Scene’s Realtime Resolution can be determined from the scale of your game world. For example, is your Scene a small, but richly populated indoor environment with a lot of variance in the bounced lighting? In this case, higher lightmap resolutions such as 2-3 texels per unit might be justified in order to capture this more detailed or ‘high-frequency’ lighting.

  In the case of an outdoor environment, an appropriate lightmap resolution might be be somewhere between 0.5 -1 texels per unit for large objects within the Scene, or 0.1 - 0.5 texels for the terrain.

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/f0715862-d5b0-4a2d-9d7e-d7ecdeefc7ec_640.jpeg.1000x0x1.webp]]

- Indirect Resolution

  It is usually recommended to reduce the accuracy during the lighting effect debugging stage.

- Ambient Occlusion

  It is usually recommended to disable it during the lighting effect debugging stage.
