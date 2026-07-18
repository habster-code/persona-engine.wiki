This section will collect common issues and their solutions.
To help keep this list up to date, please test the plugin and, if you encounter any errors, report them in the Issues section.

### ❗Error occurring when entering a dialogue:

> RuntimeError: The native library cannot be correctly loaded. It could be one of the following reasons:
> 1. No LLamaSharp backend was installed. Please search LLamaSharp.Backend and install one of them.
> 2. You are using a device with only CPU but installed cuda backend. Please install cpu backend instead.
> 3. One of the dependencies of the native library is missing. Please use ldd on Linux, dumpbin on Windows, and otool on macOS to check if all dependencies of the native library are satisfied. Generally you can find the libraries under your output folder.
> 4. Try to compile llama.cpp yourself to generate a libllama library, then use `LLama.Native.NativeLibraryConfig.WithLibrary` to specify it at the very beginning of your code. For more information about compilation, please refer to the LLamaSharp repo on GitHub.

**Breakdown of solutions per point:**

1. Go to **ModelSettings** and select the required backend so that its files appear in the active folder `(Persona Engine -> Plugins -> LlamaBackend)`.

2. If you selected **CUDA**, verify that it is installed on your system (for Nvidia graphics cards only!).

3. Open **Setup Dependencies** – it shows which components are installed and which are not. If anything is missing, install the necessary components. If the error persists, delete the Library folder in the project root and restart Unity.

4. For help with this issue, refer to the [official LlamaSharp repository](https://github.com/SciSharp/LLamaSharp).