The use of textures, materials and meshes is in declaration-reference manner. For example, if you want to create a material which uses texture A as normal map, you should first do declaration: put A in textures part of scene description file; In addition, if you want to create an instance that uses mesh B and material C, you should put B in meshes part and C in materials part. A example declaration-reference procedure is shown below:
```json
    "textures": [
        {
            "name": "cloth",
            "path": "textures/Clothes_emissive.png"
        }
    ],
    "materials": [
        {
            "name": "cloth",
            "type": "brdf_emissive",
            "radiance_texture": "cloth"
        }
    ],
    "meshes": [
        {
            "name": "cloth3",
            "path": "Cloth3.obj"
        }
    ],
    "instances": [
        {
            "mesh": "cloth3",
            "material": "cloth"
        }
    ]
```
where texture "cloth" is referenced by material "cloth", mesh "cloth3" and material "cloth" are referenced by instances[0].

|  key   | type  | description |
|  ----  | ----  | ----  |
| name | string | brief alias of the texture to be loaded |
| path | string | absolute/relative path of the texture |
| :heavy_plus_sign:gamma | float | gamma correction for ldr image, data=pow(texture, gamma) (default 1.0)|

This page is still in progress.