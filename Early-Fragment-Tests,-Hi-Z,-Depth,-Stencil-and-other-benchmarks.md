Here are example benchmarks on Nvidia 1060 with a texture sampler heavy shader:
1) 17FPS No tests, no depth attachment
2) 60FPS Depth test enabled
3) 12FPS Depth test enabled and writing `gl_FragDepth = gl_FragCoord.z;` in the shader
4) 60FPS `gl_FragDepth = gl_FragCoord.z;`  with `#extension GL_ARB_conservative_depth: enable` and `layout (depth_unchanged) out float gl_FragDepth;`
5) 60FPS `gl_FragDepth = gl_FragCoord.z;` with `layout(early_fragment_tests) in;`
6) 14FPS `gl_FragDepth = gl_FragCoord.z;`  with `#extension GL_ARB_conservative_depth: enable` and `layout (depth_less) out float gl_FragDepth;` 
7) 14FPS `gl_FragDepth = gl_FragCoord.z-0.00001;`  with `#extension GL_ARB_conservative_depth: enable` and `layout (depth_less) out float gl_FragDepth;`
8) 60FPS `gl_FragDepth = gl_FragCoord.z-0.00001;`  with `#extension GL_ARB_conservative_depth: enable` and `layout (depth_unchanged) out float gl_FragDepth;`

It's surprising that 6,7 do not work, as they are consistent with the direction the the depth buffer (its a reverse depth buffer).
Obivously (8) produces incorrect results, but that violates the GL spec as from the > ARB_conservative_depth  :

> The layout qualifier for gl_FragDepth specifies constraints on the final
        value of gl_FragDepth written by any shader invocation.  GL implementations
        may perform optimizations assuming that the depth test fails (or passes) 
        for a given fragment if all values of gl_FragDepth consistent with the layout
        qualifier would fail (or pass).  If the final value of gl_FragDepth
        is inconsistent with its layout qualifier, the result of the depth test for
        the corresponding fragment is undefined.  However, no error will be
        generated in this case.  When the depth test passes and depth writes are
        enabled, **the value written to the depth buffer is always the value of**
        **gl_FragDepth, whether or not it is consistent with the layout qualifier**.

Naughty naughty NVIDIA...
