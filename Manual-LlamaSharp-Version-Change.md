## 🔄Manual LlamaSharp Version Change
If you want to use a different version of LlamaSharp (for example, a newer or older one than the version included with the plugin), follow the steps below:
1. Remove the current LlamaSharp files:
- `LlamaSharp.dll` and its corresponding `.meta` file from the `Assets/PersonaEngine/Plugins` folder.
- All `.bytes` files from the following folders (the folders themselves can be kept):
  - `Assets/StreamingAssets/LLamaBackends/Windows/CPU`
  - `Assets/StreamingAssets/LLamaBackends/Windows/CUDA12`
  - `Assets/StreamingAssets/LLamaBackends/Windows/Vulkan`
