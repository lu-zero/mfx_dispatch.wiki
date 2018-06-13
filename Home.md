## Intel Media SDK dispatcher library

This wiki holds a some documentation about building the mfx_dispatch as well as a few notes about Intel QuickSync/MediaSDK development. 

## Hardware support
Small summary of what to expect depending on your cpu.
The later lines include the previous.

| Platform Name | Graphics | Features Added |
|-|-|-|
|  Ironlake       |  gen5      | MPEG-2, H.264 decode. |
|  Sandy Bridge   |  gen6      | VC-1 decode, H.264 encode. |
|  Ivy Bridge     |  gen7      | JPEG decode, MPEG-2 encode. |
|  Bay Trail      |  gen7      ||
|  Haswell        |  gen7.5    ||
|  Broadwell      |  gen8      | VP8 decode. |
|  Braswell       |  gen8      | H.265 decode; JPEG, VP8 encode. |
|  Skylake        |  gen9      | H.265 encode. |
|  Apollo Lake    |  gen9      | VP9, H.265 Main10 decode. |
|  Kaby Lake      |  gen9.5    | VP9 profile 2 decode; VP9, H.265 Main10 encode. |
|  Coffee Lake    |  gen9.5    ||
|  Gemini Lake    |  gen9.5    ||
|  Cannonlake     |  gen10     ||


### Table of content
See the [list of pages](https://github.com/lu-zero/mfx_dispatch/wiki/_pages) for something that looks like a 'Table of Content'