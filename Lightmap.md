[Precomputed Realtime GI (Global Illumination)](https://learn.unity.com/tutorial/precomputed-realtime-gi-global-illumination#)
---

- Generate Lightmap UVs

  The model of baking lightmap needs uv2, so if you don't add uv2 to your model, you need to turn Generate Lightmap UVs on

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/GenerateLightmapUVs.png]]

- Scale In Lightmap

  In order to minimize the number of lightmap textures, you can adjust Scale In Lightmap, default = 1

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/ScaleInLightmap.png]]

- Indirect Resolution

  Often your Scene’s Realtime Resolution can be determined from the scale of your game world. For example, is your Scene a small, but richly populated indoor environment with a lot of variance in the bounced lighting? In this case, higher lightmap resolutions such as 2-3 texels per unit might be justified in order to capture this more detailed or ‘high-frequency’ lighting.

  In the case of an outdoor environment, an appropriate lightmap resolution might be be somewhere between 0.5 -1 texels per unit for large objects within the Scene, or 0.1 - 0.5 texels for the terrain.

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/indirect_resolution.jpg]]

  It is usually recommended to reduce the accuracy during the lighting effect debugging stage.

- Lightmap Resolution

  It is generally recommended to set to 10 times the size of **Indirect Resolution**.

- Ambient Occlusion

  It is usually recommended to disable it during the lighting effect debugging stage.

- Realtime Global Illumination

  It consumes more system resources, so don’t use it on mobile games.

Summary
---
现在提供给大家一些光照经验总结，基本上代表了现在光照技术，使用Unity制作移动平台光照时最重要的建议。
  - 首选线性空间作为项目的开发环境，Gamma空间适合Opengl3.0之前时代的项目。
  - 在线性空间下，Direction light（主光源）白天强度在1.5-1.8之间，夜间月光在0.4-0.7之间。
  - 在Gamma空间下，Direction light（主光源）白天强度在0.5-1之间，夜间月光在0.2－0.5之间。
  - 光照的Indirect强度不能高过直接光的强度，在线性空间下间接光一般小于1。
  - 在Englighten渲染模式下，尽可能的降低植被的Cluster Resolution，提高渲染效率。
  - 静态物体尽可能优化掉不需要烘焙的部分，提高重要物体的Lightmap精度。不参与烘焙的物体使用Light Probe照明。
  - 优化UV Chart，单个物体UV Chart越少越好。
  - 优化不同种类的Cluster Resolution，保证不同种类的物体都有合理的计算分辨率。
  - 混合光照手机平台建议实时阴影距离控制在不超过20米。
  - 使用Unity提供的Procudral Skybox进行烘焙光照贴图。可以获得更真实的Lightmap。
  - 不轻易的调整Unity的Albedo boost和Indirect intensity强度。尽可能的保证Albedo boost =1, indirect intensity=1。

Reference
---

- [Unity的光照烘焙技术（上）](https://connect.unity.com/p/unityde-guang-zhao-hong-bei-ji-zhu-shang)

- [Unity的光照烘焙技术（下）](https://connect.unity.com/p/unityde-guang-zhao-hong-bei-ji-zhu-xia)

- [光照探针](https://connect.unity.com/p/guang-zhao-tan-zhen)

- [使用光照探针实现静态光照](https://connect.unity.com/p/guang-zhao-tan-zhen-de-jing-tai-guang-zhao)
