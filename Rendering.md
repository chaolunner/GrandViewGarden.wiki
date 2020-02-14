Rendering with Replaced Shaders
---

Some rendering effects require different cameras to render different effects for the same game object

You can try to using `Camera.RenderWithShader` or `Camera.SetReplacementShader` functions

ShaderLab
---

- [Making multiple shader program variants](https://docs.unity3d.com/Manual/SL-MultipleProgramVariants.html)

  - **Difference between shader_feature and multi_compile**

    **shader_feature** is very similar to **multi_compile**. The only difference is that Unity does not include unused variants of **shader_feature** shaders in the final build. For this reason, you should use **shader_feature** for keywords that are set from the Materials, while **multi_compile** is better for keywords that are set from code globally.

    In short, it is best to use **shader_feature** only in the following cases:

    ```
    Shader "Custom/Example"
    {
        Properties
        {
            // Will set "FANCY_STUFF" shader keyword when set
            [Toggle(FANCY_STUFF)] _Fancy ("Fancy?", Float) = 0
        }
        SubShader
        {
            Tags { "Queue"="Opaque" }

            Pass
            {
                CGPROGRAM
                #pragma shader_feature FANCY_STUFF

                #include "UnityCG.cginc"

                ...
            }
        }
    }
    ```

Skybox Production software
---

[HDR Shop](http://vgl.ict.usc.edu/HDRShop/download.php)
