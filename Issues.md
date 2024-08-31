### Help! There's a problem with the app.

Please open an issue if the problem is not already mentioned in the known issues list.

### There's an architecture error according to the quantization/imatrix/LoRA logfile.

Make an issue on the llama.cpp repo asking them to support your model in GGUF.

### The progress bar seems to be fake.

This should be fixed, however this could mean an issue with the parsing of the quantization logs.

### I can't resize the window.

While resizing using the mouse is unavailable as of now, it's possible to set the launch resolution using `AUTOGGUF_RESOLUTION` and the Ctrl+- keys to resize the window by 1.1/0.9x (default).