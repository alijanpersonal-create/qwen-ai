# Qwen 2.5 0.5B Streamlit App

A lightweight Streamlit chat application powered by the 4-bit quantized **Qwen 2.5 0.5B Instruct (GGUF)** model running on CPU via `llama-cpp-python`.

## Included Files
- `app.py`: Main Streamlit chat application with streaming responses and cached model loading.
- `requirements.txt`: Minimal Python dependencies (`streamlit`, `huggingface-hub`, `llama-cpp-python`).
- `packages.txt`: Debian system packages (`build-essential`, `cmake`) required to build `llama-cpp-python` on Streamlit Community Cloud.

## How to Deploy on Streamlit Community Cloud
1. Create a new repository on GitHub.
2. Upload `app.py`, `requirements.txt`, `packages.txt`, and `README.md` directly to the **root** of your GitHub repository.
3. Go to [Streamlit Community Cloud](https://share.streamlit.io/) and sign in with GitHub.
4. Click **Create app** -> **Yup, I have an app**.
5. Select your repository, branch (`main`), and main file path (`app.py`), then click **Deploy**.
