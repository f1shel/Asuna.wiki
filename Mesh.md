A mesh describes the graphics primitives. Up to now, Asuna supports only `.obj` mesh file and will convert all the facets to triangles.

# Perspective Camera

|  key   | type  | description |
|  ----  | ----  | ----  |
| name | string | brief alias of the mesh to be loaded |
| path | string | absolute/relative path of the mesh |
| :heavy_plus_sign:recompute_normal | bool | recompute the mesh normal (default false). *You'd better do not let Asuna compute normal for the mesh.*|
| :heavy_plus_sign:uv_scale | float2 | scale of the vertex texture coordinates, usually useful for a plane mesh (default [1,1])|

This page is still in progress.