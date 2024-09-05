AutoGGUF has three different global configurable paths:
- Models path
  - This is where source GGUF models for quantization are located
- Output path
  - This is where quantized GGUF models are saved
- Logs path
  - This is where logs for all tasks get stored

You can set and browse them below the resource monitor and backend selection menu:

![image](https://github.com/user-attachments/assets/4c1fed2c-33a4-4d1f-93eb-e4c4d48ac59b)

The following environment variables can be used to set the default folder names:
- `AUTOGGUF_MODEL_DIR_NAME` (default: "models")
- `AUTOGGUF_OUTPUT_DIR_NAME` (default: "quantized_models")