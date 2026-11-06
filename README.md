# ONNX tests in Love2D (Lua): inpainting, upscaling, background removal

This project demonstrates the use of ONNX models for inpainting, upscaling, and background removal within the Love2D framework using Lua.

## Features

- **Inpainting**: Modify parts of an image using ONNX inpainting models (fill "holes" in the image).
- **Upscaling**: Enhance image resolution using ONNX upscaling models.
- **Background Removal**: Automatically remove image backgrounds using ONNX models.
- **Colorization**: Automatically add colors to black and white images.
- **Many samples**: I've ran many ONNX models and created samples of their output (and benchmarked their run-time). Also I've collected lists of URLs to download the models.
- **Camera Management**: Manage camera views with mouse wheel and drag.

Note the following:

- **CPU and GPU (DirectML)**: The project currently supports running ONNX models on CPU, and GPU acceleration through DirectML (Windows 10+ only).
- **Threading**: The project uses threading to run ONNX models in background threads, improving performance and responsiveness.
- **FFI**: The project uses LuaJIT's FFI to interface with the ONNX Runtime C API (`onnxruntime.dll`). No additional bindings are required.

## Examples

Upscaling example (x4, took 8 seconds on my CPU):

![4x-ClearRealityV1](./_output/upscale/4x-ClearRealityV1.webp)

Background removal example (took 15 sec):

![birefnet-lite-512](./_output/bg_remove/birefnet-lite-512.webp)

Inpainting example (took 25 sec):

![inpainting_lama_2025jan](./_output/inpaint/inpainting_lama_2025jan.webp)

There are more than 110 example images located in the `_output` folder.

## Upscaling Models Benchmark

Times are measured on the author's machine. `?` means the value was not measured, `—` means DirectML was not tested for that model. `!!!` indicates impressive DirectML speedup.

| Model | Scale | Personal opinion | CPU time, seconds | DirectML time, seconds |
| --- | --- | --- | --- | --- |
| 4x-ClearRealityV1 | x4 | ADVANCED | 8 | 3 |
| 1x-Archivist_Soft | x1 | bad, eats details | 7 | 2 |
| 1x-Kim2091-DeJpeg-v0 | x1 | good | 36 | 5 |
| 1x-Restoration-jpg-ESRGAN_64nf_23nb-jpg40_60-vyls | x1 | very good | 200 | 21 !!! |
| 4xNomos2_hq_mosr_fp32 | x4 | very good, brightens image, creates halo inside | ? | 12 |
| 4xNomos2_realplksr_dysample_256_fp32_fullyoptimized | x4 | tile visible, ADVANCED | 200 | 120 |
| 4xNomosWebPhoto_esrgan_fp32_opset17 | x4 | VERY ADVANCED | 260 | 19 !!! |
| 4xNomosWebPhoto_RealPLKSR | x4 | ADVANCED | 110 | 115 |
| 4x-ClearRealityV1-fp32-opset17 | x4 | ADVANCED | 8 | 3 |
| 4x-UltraSharp-fp32-opset17 | x4 | very good, sharp | 220 | 21 !!! |
| 4x-UltraSharpV2_Lite_fp32_op17 | x4 | ADVANCED, creates halo inside | 110 | 115 |
| 1x-SuperScale_Alt_RPLKSR_S | x1 | average | 40 | 33 |
| 4x_foolhardy_Remacri | x4 | good, too sharp, creates halo inside | 220 | 20 !!! |
| 4x_NMKD-Siax_200k | x4 | very good, too sharp | ? | 19 |
| 4xPurePhoto-RealPLSKR | x4 | bad, tile visible | 118 | 120 |
| 4xPurePhoto-Span | x4 | good, darkens image | 8 | 3 |
| 4xLSDIRCompactv2 | x4 | average, creates halo inside | 8 | — |
| 4x-UniScale_Restore | x4 | good | 120 | 19 !!! |
| 4x-UniScaleV2_Sharp | x4 | good | ? | 19 |
| ArtCNN_R8F64_RGB | x2 | average, creates halo inside | 12 | — |
| hdrtvnetpp_ensemble_dynamic | x1 | bad - output in BT.2020 color, tile visible | 4 | — |
| BSRGAN | x4 | good, fixes JPEG halo | 235 | 20 !!! |
| BSRGANx2 | x2 | good, fixes JPEG halo | 230 | 19 !!! |
| BSRNet | x4 | good, fixes JPEG halo | 230 | 21 !!! |
| RealESRGAN_x4plus | x4 | average, creates halo inside | 230 | 19 !!! |
| 2x_SAFMN_PureScale | x2 | good | 710 | ? |
| 4x_SAFMN_PureScale | x4 | good | ? | 690 |
| realesr-general-wdn-x4v3 | x4 | good, creates halo inside | 15 | — |
| up4x_latest_conservative | x4 | average | 20 | — |
| upscale-realplksr-onnx_x4 | x4 | bad, artifacts | 190 | 112 |
| upscayl-remacri-4x | x4 | average, too sharp, creates halo inside | 230 | 20 !!! |
| waifu2x_vgg7_photo_noise0 | x1 | very good | 4 | — |
| waifu2x_vgg7_photo_noise3 | x1 | very good | 4 | — |
| waifu2x_vgg7_photo_scale2x | x1 | very good | 4 | 2 |
| websr_cnn2x_l_rl | x2 | average, adds JPEG halo | 2 | — |

## Running the Project

1. Download latest `onnxruntime-win-x64-1.**.zip` and extract `onnxruntime.dll` (for CPU only, not CUDA) from [Microsoft repository](https://github.com/microsoft/onnxruntime/releases) and place it in `onnxruntime` directory.
2. For GPU acceleration through DirectML, make sure your system has the necessary DirectX 12 support. Download the DirectML version of `onnxruntime.dll`, `onnxruntime_providers_shared.dll` and `DirectML.dll` (finding and downloading the files is not straightforward, so better ask in Issues if needed) and place all THREE of them in the `onnxruntime/DirectML` directory.
3. Change `WORKING_MODE` at the top of `main.lua` to start background removal, upscaling, or inpainting as needed.
4. Download and place the chosen ONNX models in the `models` folder (rename `model.onnx` to the appropriate file name as listed in the `main.lua`). Corresponding URLs are provided in the `models` folder.

    For a starting point, I recommend those relatively small and fast models:

    - Inpainting: `models/inpaint/inpainting_lama_2025jan.onnx` from [opencv on Hugging Face](https://huggingface.co/opencv/inpainting_lama/tree/main)
    - Upscaling: `models/upscale/4x-ClearRealityV1.onnx` from [kim2091 on Hugging Face](https://huggingface.co/notaneimu/onnx-image-models/tree/main)
    - Background Removal: `models/bg_remove/birefnet-lite-512.onnx` from [studioludens on Hugging Face](https://huggingface.co/studioludens/birefnet-lite-512/tree/main/onnx) and rename to `birefnet-lite-512.onnx`

5. Run the Love2D project as usual.
6. Try other working modes by changing the `WORKING_MODE` in `main.lua` to `"upscaling"`, `"inpainting"`, or `"background_removal"`.
7. Download another models and uncomment the corresponding lines in `main.lua` to use them (`MODEL_UPSCALER_PATH`, `MODEL_INPAINTER_PATH`, `MODEL_BG_REMOVER_PATH`).
8. Put your input images in the `assets` folder and update the corresponding paths in `main.lua`: `IMAGE_PATH` (the main input image) and `IMAGE_WITH_HOLES_PATH` (it's an image with transparent "holes" to be inpainted).

## Requirements

- Tested with Love2D 11.5 under Windows 10 x64

## Input image attribution

The input images used in this project (`assets/parrot.png`, `assets/eiffel_bw.png`) are for demonstration purposes only.

- Parrot image taken from here: [Parrot Image designed by kuritafsheen77 - Magnific.com](https://www.magnific.com/free-photo/closeup-scarlet-macaw-from-side-view-scarlet-macaw-closeup-head_27271706.htm). License type: Free for commercial use WITH ATTRIBUTION license.
- Eiffel Tower image taken from here: [Eiffel Tower Image by Lisa (lisadelarte)](https://unsplash.com/photos/eiffel-tower-at-paris-france-MGDIKg9Bw5U). License type: Free to use under the Unsplash License.

## License

MIT License. See the [LICENSE](LICENSE) file for more details.
