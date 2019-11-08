Rendering with Replaced Shaders
---

Some rendering effects require different cameras to render different effects for the same game object

You can try to using `Camera.RenderWithShader` or `Camera.SetReplacementShader` functions

Environment Reflections does not work in the build
---

One possibility is that you set the **Environmental Reflection Source** to **Skybox**, 

but you have not set any camera's **Clear Flag** to **Skybox** (such as most AR project), 

which may cause **Skybox Material** not to be packaged into the build version.

One solution is to set the **Environmental Reflection Source** to **Custom**, and set a Cubemap.
