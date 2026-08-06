# MiniMax H3 Pseudo T2I / Reference workflows for ComfyUI

[日本語README](README.md)

These ComfyUI workflows use MiniMax H3 as a pseudo still-image generator. They decode the smallest five-frame temporal packet and save all five frames as PNG files for comparison.

The results are five near-identical video frames, not five independent generations and not a conversion of H3 into a native text-to-image model. The intended use is to compare small differences in faces, lines, and fine detail, then keep the best frame.

## Included workflows

- `MiniMax-H3-Pseudo-T2I-5frames-SaveAll5-Compare-Sage2-SolAttn.json`
  - Text to five still frames
  - Uses the FL2VA pruned INT8 model
- `MiniMax-H3-Pseudo-Reference-5frames-SaveAll5-Compare-Sage2-SolAttn.json`
  - Reference image to five still frames
  - Uses the REF2VA pruned INT8 model
  - Select your own file in the `Load Image` node after loading the workflow

Both comparison workflows enable:

- KJNodes `MiniMax H3 Memory Efficient Sage Attention Patch` (SageAttention 2.2)
- Kijai `SolAttnPatch`
- ComfyUI native `EasyCache`

Defaults: 20 steps, `res_multistep`, EasyCache `0.05 / 0.15–0.80`, and SolAttn `tau 1.0 / 0.20–0.80`.

## Tested environment

- Windows 11
- NVIDIA RTX 4070 Ti (Ada)
- Python 3.11.15
- ComfyUI 0.30.1
- PyTorch 2.13.0 + CUDA 13.0
- SageAttention 2.2.0
- Triton Windows 3.7.1.post27

Other versions and GPUs may work but are not guaranteed. Sol-Attn is experimental/work in progress upstream. The first run can be slower while Triton compiles kernels.

## Required custom nodes

- [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes)
- [ComfyUI-SolAttn_triton](https://github.com/kijai/ComfyUI-SolAttn_triton)

EasyCache is a native node in the tested ComfyUI version. If nodes are missing, update ComfyUI and the custom nodes, then follow their upstream instructions for installing SageAttention 2.2 and Triton.

## Required models

Model repository: [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3)

Shared:

```text
ComfyUI/models/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors
ComfyUI/models/vae/minimax_h3_video_vae_fp16.safetensors
```

T2I workflow:

```text
ComfyUI/models/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors
```

Reference workflow:

```text
ComfyUI/models/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors
ComfyUI/models/vae/minimax_h3_audio_vae_fp32.safetensors
```

Model weights are not included. Review and follow the model distributor's license.

## Usage

1. Install the required models and custom nodes.
2. Drag the desired JSON file onto the ComfyUI canvas.
3. For the Reference workflow, select your image in `Reference image (<Picture 1>)`.
4. Adjust the prompt, resolution, and seed, then queue the workflow.
5. Five PNG files are saved to the ComfyUI output directory per generation.

## Notes

- SageAttention, Sol-Attn, and EasyCache can change the output. Use identical prompts, seeds, resolutions, and step counts for quality comparisons.
- For a strict baseline, restart ComfyUI and load a plain workflow without acceleration patches.
- This is an unofficial community project and is not affiliated with MiniMax, ComfyUI, or the custom-node authors.

## License

The workflow JSON files and repository documentation are released under the [MIT License](LICENSE). Models, ComfyUI, and custom nodes remain subject to their own licenses.
