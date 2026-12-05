# Inkling 2 Mini in Google Colab

Run Thinking Machines Lab's **Inkling 2 Mini** (26B MoE, 3.4B active per token, 1M context) on a free Colab GPU.

## How it works

Open `Inkling-2-Mini-Colab.ipynb` in Google Colab and run the cells in order, top to bottom:

1. Build llama.cpp from source (the model is 2 days old, so only a fresh build supports it).
2. Download a 13.6 GB Q3_K_XL quant that fits a 16 GB T4, using `huggingface_hub`.
3. Start `llama-server` and chat in its built-in web UI.

Expected time: about 10 min to build, about 5 min to download, about 2 min to load.

## Notes

- This repo is a single notebook, there is no code to install locally and no test suite.
- The model download is 13.6 GB, so Colab needs enough disk and a GPU runtime with at least 16 GB VRAM.
