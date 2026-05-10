## Model Settings
The Model Settings window is where you configure the model and its runtime environment.
### Adding LLM to the Project
1. Drag the desired .gguf file into the gray area.
2. Enter a new file name (if needed) and save the model – it will automatically be placed in the Assets/StreamingAssets/Models folder.
> The time it takes to import a model depends on its size.
3. After adding the model, you can select it from the LLM dropdown. You can add as many models as you like to the project, but only the selected one will be used for generation.

### Choosing a Backend
You can choose one of three backends to run the model:

**CPU**:

➕ works on any device without additional drivers

➕ compatible with all platforms

➖ slower inference, especially with large models

➖ no GPU acceleration

***

**CUDA12**:

➕ significant speedup on NVIDIA graphics cards that support CUDA 12 (ideal for models with many parameters)

➖ requires a compatible NVIDIA GPU and up-to-date drivers (not available on AMD or other non-NVIDIA hardware)

***

**Vulkan**:

➕ provides GPU acceleration on a wide range of hardware (AMD, Intel, and many NVIDIA cards) 

➕ works across different platforms

➖ May be less stable on some configurations

➖ performance can vary depending on the driver

➖ mot as widely tested as CUDA

## World Settings

## Characters Settings

## Customizing Character Fields

