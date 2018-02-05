Here are example benchmarks on Nvidia 1060 with a texture sampler heavy shader:
1) 17FPS No tests, no depth attachment
2) 60FPS Depth test enabled
3) 12FPS Depth test enabled and writing `gl_FragDepth = gl_FragCoord.z;` in the shader
4) 60FPS `gl_FragDepth = gl_FragCoord.z;`  with `#extension GL_ARB_conservative_depth: enable` and `layout (depth_unchanged) out float gl_FragDepth;`
5) 60FPS `gl_FragDepth = gl_FragCoord.z;` with `layout(early_fragment_tests) in;`