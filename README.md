# MiniMax H3 Pseudo T2I / Reference workflows for ComfyUI

[English README](README_EN.md)

MiniMax H3を「擬似的な静止画生成モデル」として使い、最小の5フレームをまとめてデコード・PNG保存するComfyUIワークフローです。

動画モデルの5フレームなので、5枚はほぼ同じ構図になります。線、顔、細部のわずかな揺れを比較し、好きな1枚を選ぶ用途を想定しています。真のT2Iモデルへの変換ではありません。

## 収録ワークフロー

- `MiniMax-H3-Pseudo-T2I-5frames-SaveAll5-Compare-Sage2-SolAttn.json`
  - テキストから5枚を生成
  - FL2VA pruned INT8モデルを使用
- `MiniMax-H3-Pseudo-Reference-5frames-SaveAll5-Compare-Sage2-SolAttn.json`
  - 参照画像から5枚を生成
  - REF2VA pruned INT8モデルを使用
  - 読み込み後、`Load Image`ノードで自分の画像を選択してください

両方とも次の高速化を有効にした比較用ワークフローです。

- KJNodes `MiniMax H3 Memory Efficient Sage Attention Patch`（SageAttention 2.2）
- Kijai `SolAttnPatch`
- ComfyUI標準 `EasyCache`

初期値は20 steps、`res_multistep`、EasyCache `0.05 / 0.15–0.80`、SolAttn `tau 1.0 / 0.20–0.80`です。

## 必要な環境

動作確認環境：

- Windows 11
- NVIDIA RTX 4070 Ti（Ada）
- Python 3.11.15
- ComfyUI 0.30.1
- PyTorch 2.13.0 + CUDA 13.0
- SageAttention 2.2.0
- Triton Windows 3.7.1.post27

別バージョンや別GPUでも動く可能性はありますが、保証はありません。特にSol-Attnはupstreamでもexperimental / work in progress扱いです。初回実行はTritonのコンパイルで遅くなる場合があります。

## 必要なカスタムノード

- [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes)
- [ComfyUI-SolAttn_triton](https://github.com/kijai/ComfyUI-SolAttn_triton)

EasyCacheはこの動作確認版のComfyUIでは標準ノードです。赤いノードやMissing Nodesが出た場合は、上記カスタムノードとComfyUI本体を更新し、各upstreamの手順に従ってSageAttention 2.2 / Tritonを導入してください。

## 必要なモデル

モデル配布元：[Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3)

共通：

```text
ComfyUI/models/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors
ComfyUI/models/vae/minimax_h3_video_vae_fp16.safetensors
```

T2I版：

```text
ComfyUI/models/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors
```

Reference版：

```text
ComfyUI/models/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors
ComfyUI/models/vae/minimax_h3_audio_vae_fp32.safetensors
```

モデルウェイトはこのリポジトリに含まれません。モデルの利用条件は配布元のライセンスを確認してください。

## 使い方

1. 必要モデルとカスタムノードを導入します。
2. 使いたいJSONをComfyUI画面へドラッグ＆ドロップします。
3. Reference版では`Reference image (<Picture 1>)`ノードで画像を選びます。
4. プロンプト、解像度、seedを調整してQueueします。
5. 1回の生成につき5枚のPNGがComfyUIのoutputフォルダへ保存されます。

## 注意

- SageAttention、Sol-Attn、EasyCacheは出力をbaselineと完全一致させるものではありません。品質比較では同じprompt / seed / resolution / stepsを使ってください。
- 高速化を外した厳密なbaseline比較には、ComfyUIを再起動してプレーンなワークフローを読み込む方法が安全です。
- 5フレームは独立した5回の生成ではなく、H3が共同生成する最小時間パケットです。
- 本リポジトリは非公式のコミュニティ配布物で、MiniMax、ComfyUI、各カスタムノード作者とは無関係です。

## License

ワークフローJSONと本リポジトリの文書は[MIT License](LICENSE)で配布します。モデル、ComfyUI、カスタムノードにはそれぞれのライセンスが適用されます。
