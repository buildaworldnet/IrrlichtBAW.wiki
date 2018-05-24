# What do these names mean?

## Bump Mapping
![Middle image is the bump map.](https://upload.wikimedia.org/wikipedia/commons/0/0a/Bump-map-demo-full.png)

In this image from wikipedia, the bump map is the middle one, it could essentially be identical to a heightmap used for parallax,parallax occlusion or displacement mapping which are related but separate effects.

Essentially a derivative of this heightfield is calculated at runtime from the bump map using pixel differences. The theory behind it is identical to **Dot3 Normal Mapping** and **Derivative Mapping** although in the presence of shared vertices and mipmapping the results are VASTLY different.

# What's wrong with Mikkelsen's (or Blender's) explanations?

Essentially fearmongering, with regards to whether you do calculate your tangent space with normalized (made into unit length) normal and tangent.
https://wiki.blender.org/index.php/Dev:Shading/Tangent_Space_Normal_Maps

Cross product is not a dot product, it's magnitude has no bearing on the result of the bitangent/cotangent calculation, especially if we normalize straight after.
The cross product gives us a vector perpendicular to two input vectors, I could literally scale the two inputs by arbitrary positive-valued noise and still get the same answer after normalization.

![equation](http://latex.codecogs.com/gif.latex?s%3D%5Ctext%20%7B%20sensor%20reading%20%7D) 
![](http://latex.codecogs.com/gif.download?aN%20%5Ccross%20bT%20%3D%20ab%7CN%7C%7CT%7Csin%28%5Ctheta%29)
 