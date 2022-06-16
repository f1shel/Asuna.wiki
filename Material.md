A material describes how ray behaves when bouncing at surface.

Asuna supports following materials.

# Lambertian BRDF

|  key   | type  | description |
|  ----  | ----  | ----  |
| type | string | must be "brdf_lambertian" |
| :heavy_plus_sign:diffuse_reflectance | float3 | diffuse albedo color (default [0,0,0]) |
| :heavy_plus_sign:diffuse_texture  | string | name of reference diffuse texture (default NONE) |
| :heavy_plus_sign:normal_texture | string | name of normal diffuse texture (default NONE) |

This page is still in progress.