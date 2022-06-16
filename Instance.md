An instance describes a combination of mesh, material and transformation.

|  key   | type  | description |
|  ----  | ----  | ----  |
| mesh | string | name of reference mesh |
| material | string | name of reference material |
| :heavy_plus_sign:toworld | json | see blow (default no_transformation) |

If you want the instance have transformation, you can specify `toworld`. It is a sequence of simple transformations, which will be applied to the instance successively. A typical toworld sequence is shown below:

```json
"toworld": [
    {
        "type": "rotate",
        "value": [90, 0, -98.5]
    },
    {
        "type": "translate",
        "value": [109.32, 107.883, 38.03 ]
    }
]
```

Every simple transformation requires two keys

|  key | type  | description |
|  ----  | ----  | ----  |
| type | string | type of transformation |
| value | ? | depends on type |

Asuna supports following simple transformations:

|  type of transformation | type | value | description |
|  ----  | ----  | ----  | ----  |
| rotate with respect to xyz axis | must be "rotate" | float3 | rotate degrees respect to xyz axis, rotation is applied in xyz order |
| scale | must be "scale"| float3 | xyz scale |
| translate | must be "translate"| float3 | xyz translation |
| transformation matrix | must be "matrix"| float16 | in row order (m[0,0], m[0,1]...) with translate vector=m[0:3,3] |
| rotate with respect to x axis | must be "rotx" | float | rotate degrees respect to x axis |
| rotate with respect to y axis | must be "roty" | float | rotate degrees respect to y axis |
| rotate with respect to z axis | must be "rotz" | float | rotate degrees respect to z axis |

This page is still in progress.