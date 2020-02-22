[Doc](https://github.com/chaolunner/GrandViewGarden/blob/master/Assets/nu%20Assets/Easy%20Decal/easy_decal_doc.pdf)
---

FAQ
---

- Why box projector is not working properly?

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/box-projector-problem.png]]

  Because the box projector needs to get the tangent calculation of the mesh, you need to ensure that your model is readwriteable and that your gameobject containts collider and meshrenderer components.

  [[https://github.com/chaolunner/GrandViewGarden/wiki/images/box-projector-mesh-read-write-enabled.png]]
