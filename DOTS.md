[DOTS Packages](https://unity.com/dots/packages)
---

Our Data-Oriented Technology Stack (DOTS) makes it possible to take full advantage of today’s multicore processors without the heavy programming headache. The stack consists of a growing number of packages.

Getting started with DOTS
---

Get access to DOTS packages through the [Unity Package Manager](https://docs.unity3d.com/Manual/upm-ui.html?_ga=2.259383629.656286992.1583723062-1342533300.1570933111). To see the complete list, select **Advanced > Show preview packages**. As a first step, we recommend adding the [Entities](https://docs.unity3d.com/Packages/com.unity.entities@0.7/manual/index.html) packages and the [Hybrid Renderer](https://docs.unity3d.com/Packages/com.unity.rendering.hybrid@0.3/manual/index.html).

Convert GameObject to Entity
---

Add **ConvertToEntity** component to GameObject.

[[https://github.com/chaolunner/GrandViewGarden/wiki/images/convert-gameobject-to-entity.png]]

How to Create a Component
---

Click in turn **Create > ECS > Runtime Component Type**.

[[https://github.com/chaolunner/GrandViewGarden/wiki/images/dots-create-component.png]]

If you want to add your component to a GameObject, make sure you added **GenerateAuthoringComponent** Attribute to your component.

[[https://github.com/chaolunner/GrandViewGarden/wiki/images/dots-generate-authoring-component.png]]


How to Create a System
---

Click in turn **Create > ECS > System**.

[[https://github.com/chaolunner/GrandViewGarden/wiki/images/dots-create-system.png]]

How to quickly convert your project to DOTS
---

- **Managed IComponentData**

  It is helpful to use a managed IComponentData (that is, IComponentData declared using a class rather than struct) to help port existing code over to ECS in a piecemeal fashion, interoperate with managed data not suitable in ISharedComponentData, or to prototype a data layout.

  Because managed IComponentData is a managed type, it has the following performance drawbacks compared to valuetype IComponentData:

  - **It cannot be used with the Burst Compiler**
  - **It cannot be used in job structs**
  - **It cannot use Chunk memory**
  - **It requires garbage collection**

  You should try to limit the number of managed components, and use blittable types as much as possible.

  ```
  using Unity.Entities;
  using System;

  [Serializable]
  [GenerateAuthoringComponent]
  public class ExampleComponent : IComponentData // use class replace struct, allows you edit reference type (eg. string, gameobject) in Inspector
  {
      public string Name;
      public GameObject Prefab;
  }
  ```

- **System in the Main Thread**

  ```
  using Unity.Entities;
  using Unity.Jobs;

  // AlwaysSynchronizeSystem can be applied to a JobComponentSystem to force it to synchronize on all of its dependencies before every update.
  // This attribute should only be applied when a synchronization point is necessary every frame.
  [AlwaysSynchronizeSystem]
  public class ExampleSystem : JobComponentSystem
  {
      protected override JobHandle OnUpdate(JobHandle inputDependencies)
      {
          Entities
          .WithoutBurst()
          .ForEach((ExampleComponent exampleComponent) => {
          }).Run();

          return default;
      }
  }
  ```
