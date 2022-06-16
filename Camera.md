A camera model describes how ray passes through lens, hits the film plane and forms the final image. A typical camera json element is composed of 3 parts.

```json
{
  "type": ...,
  "film": {
    "resolution": [800, 600]
  },
  ...
}
```
`type` specifies which camera model Asuna will use. `film` specifies the properties of film plane. Up to now, it only has `resolution` which describes the size of output image in `[width, height]` manner. Following these 2 parts is the camera-model-specific data.

Asuna supports following camera models.

# Perspective Camera

|  key   | type  | description |
|  ----  | ----  | ----  |
| type | string | must be "perspective" |
| film | json |  |
| fov  | float | a postive float number in [0, 180) |
| :heavy_plus_sign:aperture | float | radius of camera aperture (default 0.0)|
| :heavy_plus_sign:focal_distance | float | distance of focal length (default 0.1) |

# OpenCV Pinhole Camera

|  key   | type  | description |
|  ----  | ----  | ----  |
| type | string | must be "opencv" |
| film | json |  |
| fx | float | focal length in x axis |
| fy | float | focal length in y axis |
| cx | float | optical center in x axis |
| yc | float | optical center in y axis |

In fact, `fx,fy,cx,cy` is equivalent with opencv camera intrinsic matrix K. Note that though loader is ok to load opencv camera json element, it is not supported by the ray tracing pipeline of Asuna now, which corresponds to the ray generation process in `src/shaders/raytrace.projective.rgen`.

This page is still in progress.