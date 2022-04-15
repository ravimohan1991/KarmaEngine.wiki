Here we maintain Catalog of terminologies to be in strict conformation with AAA jargon with good fidelity.

**1. Texture**
In gaming, texture is an abstraction of memory accessibility for rendering-relevant data organization. It manifests in variety of forms known as Texture Maps. Mathematically, I would like to imagine a function with domain as data (stored in specific way in the memory), valued in rendering specific, per pixel(?) information (pixel color, z-depth, and other surface properties).  _A texture might be used as a stand-alone data table._
Examples:
* [Bitmap](https://docs.microsoft.com/en-us/dotnet/desktop/winforms/advanced/types-of-bitmaps?view=netframeworkdesktop-4.8#:~:text=A%20bitmap%20is%20an%20array,be%20assigned%20to%20that%20pixel): The usual image storing format.
* Light Map: The data of pre-computed lighting ([Phong-reflection](https://en.wikipedia.org/wiki/Phong_reflection_model)) for each pixel. Same data can be stored per vertex basis (in the vertex attributes with strides). At runtime, the light map texture is projected onto the objects in the scene in order to determine the light’s effects on them.
* Diffuse Map: The amount of fading (diffusive) of the colors on surface.

The coordinate chart for textures are generally named UV (and W for three-dimensional textures) which are normalized maps for projecting data onto the triangulated meshes. For detailed information we refer to [GEA](https://www.gameenginebook.com/) (second edition, section 10.1.2.5).

![image](https://user-images.githubusercontent.com/2173654/163511785-eef5a6b1-7927-4cd3-843d-468a9877bee4.png)

----------------------------------------