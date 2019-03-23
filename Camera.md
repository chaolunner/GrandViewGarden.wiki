How can I know if a gameObject is 'seen' by a particular camera?
---

- If this gameObject has Renderer component, you can use `Renderer.isVisible`

- Otherwise
```
  public bool I_Can_See(GameObject go)
  {
      Plane[] planes = GeometryUtility.CalculateFrustumPlanes(Camera.main);
      Collider col = go.GetComponent<Collider>();

      if (GeometryUtility.TestPlanesAABB(planes, col.bounds))
      {
　　　     return true;
      }
　　  else
      {
　　　     return false;
      }
  }
```