Welcome to the Asuna wiki! Asuna is a renderer based on vulkan ray tracing pipeline. 

This wiki documents the usage, file format, and internal design of the Asuna renderer. It is currently a work in progress, hence some parts may still be incomplete or missing.

# Scene description file

Scene is described by a json file in Asuna. A typical scene description json is shown as below:

```json
{
  "state": { ... },
  "camera": { ... },
  "lights": [ ... ],
  "textures": [ ... ],
  "materials": [ ... ],
  "meshes": [ ... ],
  "instances": [ ... ],
  "shots": [ ... ]
}
```

Scene description file is typically composed of 7 parts:

* `state`: settings for path integrator and post processor. **This part is required for the scene file.**
* `camera`: settings for camera used in the scene. Up to now, Asuna supports only one camera per scene. **This part is required for the scene file.**
* :heavy_plus_sign:`lights`: all the lights in the scene. *This part is optional.*
* :heavy_plus_sign:`materials`: all the materials in the scene. *This part is optional.*
* :heavy_plus_sign:`textures`: all the textures in the scene. *This part is optional.*
* `meshes`: all the meshes in the scene. **This part is required for the scene file.**
* `instances`: all the instances in the scene. A instance is composed of a `mesh`, a `material` and a transformation used for that mesh. **This part is required for the scene file.**
* :heavy_plus_sign:`shots`: shot is used to describe the pose or extrinsic parameter of the camera and the `state` used for that pose. A scene can have multiple shots, so you can render multi view images. *This part is optional.*

Example scene file can be found in [Cornell Box](https://github.com/f1shel/Asuna/wiki/Example:-Cornell-Box) and [Asuna-Scenes](https://github.com/f1shel/Asuna-scenes).

For more details of forementioned 8 parts, please refer to their corresponding pages.

* [State](https://github.com/f1shel/Asuna/wiki/State)
* [Camera](https://github.com/f1shel/Asuna/wiki/Camera)
* [Light](https://github.com/f1shel/Asuna/wiki/Light)
* [Texture](https://github.com/f1shel/Asuna/wiki/Texture)
* [Mesh](https://github.com/f1shel/Asuna/wiki/Mesh)
* [Material](https://github.com/f1shel/Asuna/wiki/Material)
* [Instance](https://github.com/f1shel/Asuna/wiki/Instance)
* [Shot](https://github.com/f1shel/Asuna/wiki/Shot)