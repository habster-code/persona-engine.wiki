This section explains how to build your Unity project with Persona Engine, what happens during the build, and how the plugin ensures that only the necessary files end up in the final executable.
## 🧹Automatic model filtering
Persona Engine includes a script called `BuildModelSelector` that runs automatically before and after every build. Its job is to keep your final game as small as possible:
* **Before the build**: The script moves all `.gguf` files from `Assets/StreamingAssets/Models` to a temporary backup folder, except the model currently selected in the Model Settings window. If the selected model is not yet inside `Assets/StreamingAssets/Models`, the script copies it there first.

* **After the build (or if the build fails)**: All previously moved models are restored to their original location, so nothing is lost in the editor.

This means you can keep multiple models in your project for testing, but only one will be packaged into the final game.

## ✅Final build
The final build includes:
* all `Runtime/` scripts of Persona Engine,
* the `UIDocument` assets and the UI Toolkit theme (`.tss` file),
* the contents of `StreamingAssets`:
  * the selected `.gguf` model in Model Settings (only one),
  * the native backend libraries (`.bytes` files) for CPU, CUDA 12 and Vulkan,
  * `WorldInfo.txt` (the world description),
  * `CharactersData/` (all character JSON files).

At runtime, the `BackendSelection` detects the player’s hardware and copies the appropriate backend libraries next to the executable, ensuring the game runs with the best available performance (CPU, CUDA, or Vulkan). The other backends remain unused in `StreamingAssets`.

> You can change the contents of the WorldInfo.txt files and the characters folder directly in the build. And even change the model.