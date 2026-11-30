# TRELLIS Studio model downloads

This repository hosts versioned copies of selected upstream model files used by [TRELLIS Studio](https://github.com/yoslo59/TRELLIS-Studio). Studio's application and Windows installers are published in the [application repository](https://github.com/yoslo59/TRELLIS-Studio/releases).

## TOPOS DiT geometry checkpoint

TOPOS reconstructs a 3D head from a portrait. Its authors publish the DiT checkpoint on Google Drive. This community mirror offers a second download location for the same model used by Studio's optional face refinement component. [Upstream project and original download](https://github.com/ymxbj/TOPOS/blob/581ad9e218cc7559072960ea44464014c808cef3/README.md#pretrained-checkpoints)

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `TOPOS-DiT.model.pth.gz` | 2071927053 | `5300e7131f4e0c36b79838d224cc72d118b85c3026ada40ac04d6f2248ffe3b6` |
| `TOPOS-DiT.model.pth` after gzip extraction | 2228761001 | `10143fd11c43651ecd3c8109256f47b9703b5eaf9b5ae50ee28545132424730d` |

Download the gzip archive from the [TOPOS DiT v1 release](https://github.com/yoslo59/trellis-studio-models/releases/tag/topos-dit-v1). For manual installation, extract the single `.pth` file, verify its SHA-256, place it in `models/topos/` under the Studio installation directory and run **Repair or resume components**.

The TOPOS authors license the checkpoint under the MIT license. Copyright (c) 2026 HUJING Digital Media & Entertainment Group. The upstream notice is distributed with the release and included in this repository. [License](LICENSE) · [Upstream license](https://github.com/ymxbj/TOPOS/blob/581ad9e218cc7559072960ea44464014c808cef3/LICENSE)
