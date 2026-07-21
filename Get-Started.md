## 📥Installation
### 🧩Installation Persona Engine
You can install the plugin in one of two ways:
* [Unity Asset Store](https://assetstore.unity.com/packages/tools/ai-ml-integration/persona-engine-379076)
* GitHub - go to the [Releases](https://github.com/habster-code/persona-engine/releases) page, download the latest `.unitypackage`, drag it into the editor window or use `Assets → Import Package → Custom Package…`.

After importing, a Persona Engine menu will appear in Unity's main menu.

> **Important**! After importing the plugin, many errors may appear in the console. These errors are all related to missing dependencies, so they will disappear once the dependencies are installed.

### 📚Installation NuGetForUnity
NuGetForUnity is required to install the dependencies needed for Persona Engine to work.

> **Important!** Before installation, check if `.NET Framework` is selected in the settings. Unity automatically sets `.NET Standard 2.1`, which prevents NuGet from working. Go to `Edit → Project Settings → Player → Other Settings → Api Compatibility Level`. After changing the setting, restart the editor.

1. Download NuGetForUnity from the [official repository](https://github.com/GlitchEnzo/NuGetForUnity).
After importing, a NuGet menu will appear in Unity's main menu also.
> Since 1.0.1v, NuGetForUnity is installed via the plugin's component installation window. However, if you prefer to install it manually and wish to stay informed about the author's updates, you can skip this step.
2. Open **NuGet → Manage NuGet Packages** and install the dependencies in this list:
* CommunityToolkit.HighPerformance 8.4.0
* Microsoft.Bcl.AsyncInterfaces 10.0.3
* Microsoft.Bcl.Numerics 9.0.9
* Microsoft.Extensions.AI.Abstractions 10.3.0
* Microsoft.Extensions.DependencyInjection.Abstractions 9.0.9
* Microsoft.Extensions.Logging.Abstractions 10.0.2
* System.Diagnostics.DiagnosticSource 9.0.9
* System.IO.Pipelines 9.0.9 
* System.Numerics.Tensors 9.0.9
* System.Text.Encodings.Web 9.0.9 
* System.Text.Json 9.0.9 

### ⚙️Auto-installation components
In the new version, it is now possible to install specific components directly through the plugin itself, namely:
* LLM.
* NuGetForUnity.

The setup window opens automatically after adding the plugin to a new project. If the window **does not** open, go to `Tools -> Persona Engine -> Setup Dependencies`.

You can choose what to install. If something is already present in your project, a **checkmark (✓)** will appear next to it.
Nevertheless, the libraries from NuGetForUnity must be installed manually (see above).

Click the install button at the bottom. After all components have been downloaded (including those installed manually), click the verification button.

## 🚀Quick Start
After completing the installation, you can verify the plugin's functionality in a few minutes.
1. Open **Persona Engine → Model Settings**.

2. From the dropdown list "LLM" choose tinyllama.gguf.

3. From the dropdown list "Backend" choose [backend ](https://github.com/habster-code/persona-engine/wiki/How%E2%80%91To-Guides#choosing-backend) (CPU, CUDA12 or Vulkan).

4. Navigate to `Assets/PersonaEngine/Demo/Scenes/DialogueScene.unity` and load it.

5. Start the scene (press Play) and click the button "Start Dialogue". A dialogue interface should appear and the character will respond.
> The first response may take some time (anywhere from a few seconds to a couple of minutes) — this is normal. Subsequent replies will be generated faster.

## 🔄Manual LlamaSharp version change
If you want to use a different version of LlamaSharp (for example, a newer or older one than the version included with the plugin), follow the steps below:

**1. Remove the current LlamaSharp files**:
* `LlamaSharp.dll` file from the `Assets/PersonaEngine/Plugins` folder.
* All `.bytes` files from the following folders (the folders themselves can be kept):
  * `Assets/StreamingAssets/LLamaBackends/Windows/CPU`
  * `Assets/StreamingAssets/LLamaBackends/Windows/CUDA12`
  * `Assets/StreamingAssets/LLamaBackends/Windows/Vulkan`

**2. Install the desired version via NuGetForUnity:**
- Open **NuGet → Manage NuGet Packages** (install the tool if it is not already installed, following [the installation instructions](https://github.com/habster-code/persona-engine/wiki/Get-Started#installation-nugetforunity)).
* Search for `LLamaSharp`, select the version you want, and install it.
* Install the corresponding backends: `LLamaSharp.Backend.Cpu` (required), `LLamaSharp.Backend.Cuda12` and/or `LLamaSharp.Backend.Vulkan` (optional, depending on your hardware).

**3. Move the native backend libraries:**
* Locate the folder `Packages/LLamaSharp.Backend.Cpu` (and similarly for CUDA/Vulkan if installed).
* Copy all `.dll` files from those folders into the matching subfolders of `StreamingAssets/LLamaBackends/Windows`.
> **Important:** Rename their extension from `.dll` to `.bytes`.

> If the `ggml-cpu.dll` is missing from the Vulkan and CUDA backend folders, copy it from the CPU backend folder. If the system displays errors or the model does not respond, try changing the name of `llama.dll` to `libllama.dll`.

**4. Place the new LlamaSharp.dll into the Plugins folder:**
* Copy `LlamaSharp.dll` from the `Assets/Packages/LLamaSharp` folder to `Assets/PersonaEngine/Plugins`.
* In the Unity Inspector, make sure that **Editor** and **Standalone** are enabled.
* After that, delete the duplicates from the `Assets/Packages` folder.

**5. Restart the Unity Editor** and test the plugin in the demo scene.