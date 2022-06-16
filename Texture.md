A texture describes a 2D resources that can be mapped to the object surface.

Asuna supports loading `.jpg/.png/.bmp/.tga/.exr/.hdr` image as texture.

|  key   | type  | description |
|  ----  | ----  | ----  |
| name | string | brief alias of the texture to be loaded |
| path | string | absolute/relative path of the texture |
| :heavy_plus_sign:gamma | float | gamma correction for ldr image, data=pow(texture, gamma) (default 1.0)|

This page is still in progress.