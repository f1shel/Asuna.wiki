# 7 Parts of a Scene Description File

Scene is described by a json file in Asuna. A typical scene description json is shown as below:

```json
{
  "state": {
    ...
  },
  "camera": {
    ...
  },
  "lights": [
    ...
  ],
  "materials": [
    ...
  ],
  "meshes": [
    ...
  ],
  "instances": [
    ...
  ],
  "shots": [
    ...
  ]
}
```

Scene description file is typically composed of 7 parts:

* `state`: settings for path integrator and post processor. **This part is required for the scene file.**
* `camera`: settings for camera used in the scene. Up to now, Asuna supports only one camera per scene. **This part is required for the scene file.**
* `lights`: all the lights in the scene. *This part is optional.*
* `materials`: all the materials in the scene. *This part is optional.*
* `meshes`: all the meshes in the scene. **This part is required for the scene file.**
* `instances`: all the instances in the scene. A instance is composed of a `mesh`, a `material` and a transformation used for that mesh. **This part is required for the scene file.**
* `shots`: shot is used to describe the pose or extrinsic parameter of the camera and the `state` used for that pose. A scene can have multiple shots, so you can render multi view images. *This part is optional.*

For more details of forementioned 7 parts, please refer to their corresponding pages.

# Example: Cornell Box

```json
{
  "state": {
    "path_tracing": {
      "spp": 64,
      "max_path_depth": 64
    }
  },
  "camera": {
    "type": "perspective",
    "fov": 19.5,
    "film": {
      "resolution": [720, 720]
    }
  },
  "lights": [
    {
      "type": "rect",
      "position": [-0.24, 1.98, -0.22],
      "v1": [0.23, 1.98, -0.22],
      "v2": [-0.24, 1.98, 0.16],
      "radiance": [17, 12, 4],
      "double_side": false
    }
  ],
  "materials": [
    {
      "name": "LeftWall",
      "type": "brdf_lambertian",
      "diffuse_reflectance": [0.63, 0.065, 0.05]
    },
    {
      "name": "RightWall",
      "type": "brdf_lambertian",
      "diffuse_reflectance": [0.14, 0.45, 0.091]
    },
    {
      "name": "Floor",
      "type": "brdf_lambertian",
      "diffuse_reflectance": [0.725, 0.71, 0.68]
    },
    {
      "name": "Ceiling",
      "type": "brdf_lambertian",
      "diffuse_reflectance": [0.725, 0.71, 0.68]
    },
    {
      "name": "BackWall",
      "type": "brdf_lambertian",
      "diffuse_reflectance": [0.725, 0.71, 0.68]
    },
    {
      "name": "ShortBox",
      "type": "brdf_lambertian",
      "diffuse_reflectance": [0.725, 0.71, 0.68]
    },
    {
      "name": "TallBox",
      "type": "brdf_lambertian",
      "diffuse_reflectance": [0.725, 0.71, 0.68]
    }
  ],
  "meshes": [
    {
      "name": "ceiling",
      "path": "ceiling.obj"
    },
    {
      "name": "floor",
      "path": "floor.obj"
    },
    {
      "name": "leftwall",
      "path": "leftwall.obj"
    },
    {
      "name": "rightwall",
      "path": "rightwall.obj"
    },
    {
      "name": "backwall",
      "path": "backwall.obj"
    },
    {
      "name": "shortbox",
      "path": "shortbox.obj"
    },
    {
      "name": "tallbox",
      "path": "tallbox.obj"
    }
  ],
  "instances": [
    {
      "mesh": "floor",
      "material": "Floor"
    },
    {
      "mesh": "ceiling",
      "material": "Ceiling"
    },
    {
      "mesh": "leftwall",
      "material": "LeftWall"
    },
    {
      "mesh": "rightwall",
      "material": "RightWall"
    },
    {
      "mesh": "backwall",
      "material": "BackWall"
    },
    {
      "mesh": "shortbox",
      "material": "ShortBox"
    },
    {
      "mesh": "tallbox",
      "material": "TallBox"
    }
  ],
  "shots": [
    {
      "type": "lookat",
      "eye": [0, 1, 6.8],
      "lookat": [0, 1, 0],
      "up": [0, 1, 0]
    }
  ]
}

```

This page is still in progress.