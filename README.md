# Dory2 llama.cpp CUDA для Windows

Сборка `llama-server` с CUDA 12.8 для архитектуры sm_89 (RTX 40).

## Запуск

Поместите GGUF рядом с этим архивом и выполните:

`llama-server.exe -m model.gguf --host 127.0.0.1 --port 8080`

Нужны CUDA 12 и видеокарта NVIDIA. В архиве лежат `cublas64_12.dll` и `cublasLt64_12.dll`.
