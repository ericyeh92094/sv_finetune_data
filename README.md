# SenseVoice Fine-tuning - Large Data Files

This repository contains the large data files and trained models for the [sv_finetune](https://github.com/ericyeh92094/sv_finetune) project.

## Contents

### ONNX Models
- `onnx_models/` - Exported ONNX models for deployment
  - `sensevoice_v1_finetuned.onnx` - Version 1 ONNX model
  - `sensevoice_v1_finetuned.int8.onnx` - Version 1 quantized INT8 model
  - `sensevoice_v2_finetuned.onnx` - Version 2 ONNX model
  - `sensevoice_v2_finetuned.int8.onnx` - Version 2 quantized INT8 model
  - Token files for vocabulary

### Checkpoints
- `checkpoints/` - PyTorch model checkpoints
  - `sensevoice_zh_combined_v2.pt` - Combined zh-CN and zh-TW model
  - `sensevoice_zh_tw_funasr.pt` - Traditional Chinese Taiwan model

### Audio Samples
- `audio_samples/` - Sample audio files from Common Voice dataset (100 files)
  - Traditional Chinese (Taiwan) speech samples

## Usage

Clone this repository alongside the main project:

```bash
git clone https://github.com/ericyeh92094/sv_finetune.git
git clone https://github.com/ericyeh92094/sv_finetune_data.git
```

Then copy or symlink the files as needed:

```bash
cd sv_finetune
ln -s ../sv_finetune_data/onnx_models onnx_models_v2
ln -s ../sv_finetune_data/checkpoints checkpoints
```

## Note

Due to GitHub's file size limits, the complete Common Voice dataset (1000+ audio files) is not included. Download the full dataset from:
- [Common Voice Dataset](https://commonvoice.mozilla.org/zh-TW/datasets)

## File Sizes

All large files are tracked using Git LFS (Large File Storage).
