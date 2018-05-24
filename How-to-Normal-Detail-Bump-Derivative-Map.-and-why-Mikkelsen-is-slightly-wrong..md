# What do these names mean?

## Bump Mapping
![Middle image is the bump map.](https://upload.wikimedia.org/wikipedia/commons/0/0a/Bump-map-demo-full.png)

In this image from wikipedia, the bump map is the middle one, it could essentially be identical to a heightmap used for parallax,parallax occlusion or displacement mapping which are related but separate effects.

Essentially a derivative of this heightfield is calculated at runtime from the bump map using pixel differences. The theory behind it is identical to **Dot3 Normal Mapping** and **Derivative Mapping** although in the presence of shared vertices and mipmapping the results are VASTLY different.

# What's wrong with Mikkelsen's (or Blender's) explanations?

## The Small and Bad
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