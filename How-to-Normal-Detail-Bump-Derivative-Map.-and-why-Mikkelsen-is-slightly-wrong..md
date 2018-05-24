# What do these names mean?

## Bump Mapping
![Middle image is the bump map.](https://upload.wikimedia.org/wikipedia/commons/0/0a/Bump-map-demo-full.png)

In this image from wikipedia, the bump map is the middle one, it could essentially be identical to a heightmap used for parallax,parallax occlusion or displacement mapping which are related but separate effects.

Essentially a derivative of this heightfield is calculated at runtime from the bump map using pixel differences. The theory behind it is identical to **Dot3 Normal Mapping** and **Derivative Mapping** although in the presence of shared vertices and mipmapping the results are VASTLY different.

You can actually convert a bump map to a (signed) tangent-space normal map fairly easily:
```glsl
vec3 alongX = vec3(1,0,(bumpMap(u+1,v)-bumpMap(u,v))*bumpiness);
vec3 alongY = vec3(0,1,(bumpMap(u,v+1)-bumpMap(u,v))*bumpiness);
tangentSpaceSignedNormalMap(u,v) = normalize(cross(alongX,alongY));
```
Going back the other way is more complicated, it requires solving a poisson equations (from gradient field to original function) or an inverse of the really large sparse matrix equivalent to the above "kernel", but it can be done.
(I've done it once through an FFT and an iFFT with frequency space multiplication of the inverse of the kernel, the ringing was baaad)

Greatest advantage of this method is ability to mix bump maps intuitively.

## Normal (Dot3) Mapping

Of this there are two major variants, object space and tangent space. Tangent Space Normal mapping is what is usually meant when one sees or hears "Normal Mapping" or the misused "Bump Mapping", its by far the longest used and most popular technique in this century's video games.

### Tangent Space Normal Mapping
![A Tangent Space Normal Map](https://upload.wikimedia.org/wikipedia/commons/2/2e/Normal_map_example_with_scene_and_result.png)

In this image from wikipedia, the normal map is the middle one. It encodes the artificial normal deviation from the normal of the surface being modified (taken to be Z+), most of the time its encoded in the RGB channels of the texture, sometimes it can be re-parametrized to optimize for blending (mipmapping) more gracefully or storage and have its Z component dropped (which can be reconstructed as `sqrt(1-x*x-y*y)`).

The way it works is you provide it with a tangent space (more on that later), which is a kind-of coordinate system aligned to the surface of your triangle. I say kind-of because it deals only with the rotation/orientation, not with translation or scaling.

The way you get a view-space normal is by applying 3x3 matrices `ViewNormalMat*WorldNormalMat*LocalTangentSpaceNormalMat*normalMapValue` , for world-space and object-space hack off 1 and 2 transforms off the front respectively.

The whole sequence of `ViewNormalMat*WorldNormalMat*LocalTangentSpaceNormalMat` (or whatever length daisy chains of transforms) can be precomputed into one matrix which nicely enough (in theory) has its columns correspond to the per-triangle (actually per-vertex) normal, tangent and bitangent.

### Object Space Normal Mapping
![Object Space Normal Mapping - image from polycount wiki](http://wiki.polycount.com/w/images/8/8a/Normalmap_worldspace.jpg)

This one is dead simple, store object-space (a.k.a. model-space) normal XYZ in signed RGB texture and just sample that and forget about interpolating the normal from the vertex shader to the pixel shader.
Works wonderfully, no seams with shared vertices, no extra tangent space per-vertex attribute and so on.

Limitations:
* Simple detailmapping is impossible/very hard
* Pixel shader actually doesn't get much faster if you want view-space normals, you still need a mat3 transform
* If your mesh doesn't have unique UVs resultant from unwrapping (box with same texture on all sides) and has a lot of repetitive texturing (long curved wall of tiles) then you will need to waste a lot of texture space
* Doesn't work with animation, skinning or deformation

### For Both Methods

Obviously simple blending is impossible here, but you could treat one normal map applied on another as the perturbation of the previous.

I will only cover the case of tangent space normal mapping here, similar logic can be applied to detail mapping an object space normal map with a tangent space one on top.
**SIDENOTE:** This is especially important (and unrelated to the choice of normal perturbation method) for blending in decals into the GBuffer!!!

Most people cite "Reoriented Normal Maps" with reverence and a hint of dark vodoo magic, but anyone with half a brain sees that simple lerping of two Dot3 normal maps (tangent or object) won't work for the same reason Goraud Shading looks bad and the same reason you need to normalize your normal in the pixel shader when rendering smooth objects.
The idea is that you can construct another tangent space for your pixel in the previous normal map, and use that tangent space to rotate (reorient) the current normal map's normal.
This is easy if the UV coordinates for sampling the two normal are the same (except for scaling) as you can simply calculate the tangent of the pixel in the normal map as `cross(vec3(0,1,0),prevNormalMapVal)`.

At a high level what is happening is:
```
ViewNormalMat*WorldNormalMat*LocalTriangleTangentSpaceMat*TSpaceFromNMap(nmap0value)* ... TSpaceFromNMap(nmapjvalue)* ... nmapNvalue
```
for N normal maps concatenated together.

**Note:** Order of concatenation matters, these are matrix transforms so it matters if you are putting a rust facet on a metal panel facet or a metal panel facet on a rust facet.

We actually apply a static small surface wrinkle detail normal map onto our dynamic FFT generated normal map for water rendering in BaW.

So I guess because I'm too lazy to layout the math for rotating the normals when different UV coordinates are used, so I'll link to "Reoriented Normal Maps" as well
https://colinbarrebrisebois.com/2012/07/17/blending-normal-maps/#more-443

## Derivative Maps

Its hard to tell apart a Z-dropped compressed tangent space normal map from a derivative map.

Don't get fooled by the marketing hype, its just plain old Bump Maps with the differencing operator precomputed (so only the Z component of `alongX` and `alongY` gets stored).
They have been invented before and have gone out of fashion some time ago, only to reappear again.

I initially thought it was just a shader optimization, but I was made aware by one blog post that the bilinear filtering leads to problems in the differencing operator.
> The main problem is that the height texture is using bilinear filtering, so the gradient between any two texels is constant. This causes large blocks to become very obvious when up close.
Obviously linear interpolation (sawtooth hat function) is a C0 function, which can only be differentiated once (except at bends), so our derivative of the linearly interpolated bump map will be rather discontinuous.

Derivative Maps store the gradient already, and thats being interpolated giving us a C0 approximation to the derivatives, which solves a large headache.

These things also blend nicely thanks to the fact that derivation of a sum is distributive!
With enough precision (no clipping at 1.0) blending two resultant derivative maps is exactly the same as a derivative map made from two blended heightmaps.

The only downside is, you need to know your maximum possible derivative size ahead of time and scale the derivatives by that, and store that scaling factor too!

# What's wrong with Mikkelsen's (or Blender's) explanations?

## The Tiny and Good
Essentially fearmongering, with regards to whether you do calculate your tangent space with normalized (made into unit length) normal and tangent.
https://wiki.blender.org/index.php/Dev:Shading/Tangent_Space_Normal_Maps

> However, in the pixel shader the "unnormalized" and interpolated vertex normal and tangent are used to decode the tangent space normal. The bitangent is constructed here to avoid the use of an additional interpolater and again is NOT normalized. 

The normalization before or after really doesn't matter (your normal map is and should be unit length vector after decompression/dequantization).

Cross product is not a dot product, it's magnitude has no bearing on the result of the bitangent/cotangent calculation, especially if we normalize straight after.
The cross product gives us a vector perpendicular to two input vectors, I could literally scale the two inputs by arbitrary positive-valued noise and still get the same answer after normalization.

Remember distributivity over scalar multiplication ?

![(aN) \times  (bT) = ab (N \times  T)](http://latex.codecogs.com/gif.download?%28aN%29%20%5Ctimes%20%28bT%29%20%3D%20ab%20%28N%20%5Ctimes%20T%29)

Normalization introduces a divide by the magnitude

![|aN \times  bT| = ab|N||T|sin(\theta)](http://latex.codecogs.com/gif.download?%7CaN%20%5Ctimes%20bT%7C%20%3D%20ab%7CN%7C%7CT%7Csin%28%5Ctheta%29)

It also mentions how computing the bitangent (a.k.a. cotangent) "is constructed here to avoid the use of an additional interpolater", not only is it an optimization but its also necessary for correctness!
But more on that later...
 
However the previous sentence in that paragraph is 100% correct.
> will keep the vertex normal and the vertex tangent normalized in the vertex shader.
If the vertex shader output orientations (normal, tangent, light vector, half vector etc.) are not unit length then pixel shader interpolated inputs will be vastly off the supposed value, it will compute a wrong weighted average.

But overall this technique is not wrong in itself.

## The Small and the Bad

I've been working on a proof for a theorem that 3 sets of 2 perpendicular vectors defined at vertices interpolated barycentric-ally across a triangle will fail to stay orthogonal to each other under some corner case conditions:
* The UV space for texturing and normal mapping is the same
* The vertices are shared

Obviously this problem is not applicable to flat shaded triangles (normals actually colinear with physical triangle plane normal).

If this theorem is true, we have two implications.

### Calculating the Bitangent in Pixel Shader is necessary, not optional [Small]

The optimization to avoid the interpolator is actually necessary, as the interpolated bitangent from vertex bitangents will not be able to stay orthogonal to either the tangent or the normal!

### Actually using the Interpolated Tangent is sketchy at best and useless at worst [Ugly]

In order for tangent space normal mapping to make sense, we need to ensure that the interpolated tangent vector is orthogonal to the interpolated normal vector.
So what the renderer (output shader) and the sampler (baker) are missing is to allow for a correction to the interpolated tangent vector in the pixel shader, before the bitangent calculation.
```glsl
tangent = tangent-normal*dot(normal,tangent);
```
We could apply some other correction.

Now this means that the bakers which implement normal map baking assuming mikkTSpace tangent spaces, would need that step applied too in reverse and you need to re-bake all your normal maps :duck: 

## The Big and the (F)Ugly