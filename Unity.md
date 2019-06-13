[Theory](https://github.com/chaolunner/CloudNotes/wiki/Unity)
---

Practice
---

- Cache Server

   - Disable Cache Server if you can't connect server, or you save scene will be very slow!

- UGUI

   - If you need to rotate ui, remember disable `pixel perfect` tick from canvas, or you'll find that your UI is shaking slightly

     [[https://github.com/chaolunner/FateForSpeed/wiki/images/UIShakingSolution.png]]

- Lightmap

   - The model of baking lightmap needs uv2, so if you don't add uv2 to your model, you need to turn Generate Lightmap UVs on

     [[https://github.com/chaolunner/FateForSpeed/wiki/images/GenerateLightmapUVs.png]]

   - In order to minimize the number of lightmap textures, you can adjust Scale In Lightmap, default = 1

     [[https://github.com/chaolunner/FateForSpeed/wiki/images/ScaleInLightmap.png]]

- [Input](https://github.com/chaolunner/FateForSpeed/wiki/Input)

- [Rendering](https://github.com/chaolunner/FateForSpeed/wiki/Rendering)

- [Camera](https://github.com/chaolunner/FateForSpeed/wiki/Camera)

- [XR](https://github.com/chaolunner/FateForSpeed/wiki/XR)
