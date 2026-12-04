# colab-prebuilt

Prebuilt binaries for Google Colab GPU runtimes, so a fresh VM can skip long compiles.

| Release tag | What | Built with |
|---|---|---|
| `sd-cli-<sd.cpp tag>-sm<arch>-cu<cuda major>` | [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) `sd-cli` (MIT) | `-DSD_CUDA=ON`, Colab system CUDA |

Each asset is a `.tar.gz` holding one `sd-cli` executable; it links against the CUDA libraries already on Colab.
