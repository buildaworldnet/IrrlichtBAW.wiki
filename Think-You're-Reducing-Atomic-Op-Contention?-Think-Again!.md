# What we tried to do

We tried to implement occlusion queries in a modern way with SSBO stores and atomics, essentially different objects are writing to associated `uint`s in an SSBO.

We did what seemed to be reasonable and is always recommended in every CUDA presentation, which is to _make sure that the separate threads/invocations in a warp/subgroup are performing atomic operations on different memory addresses (yet on the same cache line)_.

However we noticed a problem when upgrading from the naive implementation to one that used the most hardware specific `NV_shader_thread_group` extension to make sure that not only does each separate thread in a warp write to a different address, but the addresses written are in the same order as the order of the threads in the warp **AND** different SM's (Compute Units).

The problem was that suddenly the whole code was 10x up to 30x slower!
So naturally a benchmark was constructed to investigate the different methods of incrementing that counter for a large amount of pixels on screen.

# TL;DR

In the case of `atomicAdd` writing to a dynamically uniform address (possibly only atomicAdd whose return value is unused and are always adding 1u) in fragment shaders and NVidia GPUs, the shader compiler optimizes enormously and uses the black magic of thread/warp awareness to optimize your `atomicAdd` into some sort of inter-warp parallel reduction in the background.

**Definition of Dynamically Uniform Expression:** Introduced in GL 3.0+, it meant that all invocations launched by the same API call would produce the same result to the expression. It later went on to be relaxed to allow us to treat `gl_InstanceID` and `gl_DrawID` as dynamically uniform, and with Shader Model 6.0 it means that all invocations in the same sub-group/lane/warp produce the same value. 

So in that specific case don't try to be clever and reduce atomic contention.

How does this actually happen?

## Option 1: Hidden Usage of shared memory! (Unlikely)

Even though the DX, GL and Vulkan spec give us no access to shared memory during fragment shader stage, it could possibly be used by Nvidia's Shader Multiprocessors during the execution of the fragment shader for its own purposes.

That way, most atomics for a whole warp which operate on a dynamically uniform expression could take place in shared memory first (even without shared mem atomics) before being done on global memory, essentially being a parallel reduction followed by a global atomic.

This however, is unlikely for multiple reasons:
1) This would reduce occupancy for both fragment shader warps and async compute (needing to reserve 128 bytes of shared mem for each warp)
2)

## Option 2: Clever implicit usage of ARB_shader_ballot/NV_shader_thread_group

## Option 3: Hitting the old Atomic Counter Object / Occlusion Query / Transform Feedback fast-path

Intel has already stated that it implements ACBs with the same instructions and hardware as more general operations on SSBOs, CUDA and OpenCL do not have a concept of an object resembling an ACB so atomic operations can be performed on ANY global memory address.

This leads me to believe that there are fast-paths necessary for performant ACBs (internally used for Transform Feedback from Geometry Shaders) and Occlusion Queries (the old variant giving precise pixel counts) which are optimized for the specific psuedo code being executed per-thread/per-invocation

```glsl
if (someDynamicCondition) atomicAdd(output[dynamicallyUniformExpression],1u);
```

And that this optimization is generally applied in the shader compiler.

# First Round of Benchmarking

At first a complete 8 case (actually 7 without the control) benchmark was constructed.
[Appropriate Old Revision With the Old Benchmark in the Repository](https://github.com/buildaworldnet/IrrlichtBAW/tree/f9e994ef1f057054af70adc67fd04e1b4b99339d/examples_tests/29.SSBOAtomicsBenchmark)

# Benchmark and Results

[Benchmark Example](https://github.com/buildaworldnet/IrrlichtBAW/tree/master/examples_tests/29.SSBOAtomicsBenchmark)
[Benchmark Results](https://docs.google.com/spreadsheets/d/1eofxEE_4oHo9pl0B3Hqg5RkBVVO9C4gF591YFRhimXs/edit?usp=sharing)

# Open Question?

Do the same awesome optimizations happen when we feed NVidia GPUs SPIR-V shaders in Vulkan?
Is AMD just as clever?