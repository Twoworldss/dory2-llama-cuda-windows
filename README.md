# Dory2 llama.cpp CUDA for Windows

A `llama-server` build with CUDA 12.8 for sm_89 (RTX 40).

## Run

Place a GGUF file in this directory and run:

`llama-server.exe -m model.gguf --host 127.0.0.1 --port 8080`

Requires NVIDIA CUDA 12 and an NVIDIA GPU. The archive includes `cublas64_12.dll` and `cublasLt64_12.dll`.
