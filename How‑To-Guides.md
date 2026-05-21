## 🧠Model Settings
The Model Settings window is where you configure the model and its runtime environment.
You can download any model from [HuggingFace](https://huggingface.co/).
### 📥Adding LLM to the project
1. Drag the model file (.gguf) into this gray area ⬇.
<img width="449" height="93" alt="image" src="https://github.com/user-attachments/assets/54a7df2a-07d4-4e8b-934d-f0871050a618" />

2. Enter a new file name (if needed) and save the model – it will automatically be placed in the `Assets/StreamingAssets/Models` folder.
> The time it takes to import a model depends on its size.
3. After adding the model, you can select it from the LLM dropdown. You can add as many models as you like to the project, but only the selected one will be used for generation.

### ⚙Choosing backend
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

### 🎛Choosing model parameters
You can customize the model to your liking by adjusting various parameters. These settings are applied globally to the model.

* **Temperature**: Controls randomness: lower values (e.g., 0.2) make output focused and deterministic, higher values (e.g., 1.2) make it more creative and varied.

* **Top-P (Nucleus Sampling)**: Limits token selection to the smallest set whose cumulative probability reaches P. A value of 0.9 means only the most likely tokens making up 90% of the probability mass are considered.

* **Frequency Penalty**: Reduces the probability of tokens that have already appeared in the response, discouraging word and phrase repetition.

* **Presence Penalty**: Reduces the probability of tokens that have appeared at all, encouraging the model to bring up new topics.

* **Max Tokens**: The maximum number of new tokens the model can generate in a single response (does not include the prompt).

* **Context Size**: The number of tokens the model can “remember” at once. It must be larger than the prompt + response length, but smaller values save memory and speed up generation.

> To automatically set the number of GPU layers and the context window size, enable the corresponding toggle — the system will automatically select the maximum available value.

<img width="444" height="230" alt="image" src="https://github.com/user-attachments/assets/17d31042-afb0-44d3-88aa-a3cee249a3b4" />

_Model Settings - Model parameters (optimal values)_

## 🗺World Settings
In the World Settings window, you can either manually write a description of the game world, which will act as constraints for the language model, or generate it by enabling the **Generate description** checkbox.

<img width="551" height="207" alt="image" src="https://github.com/user-attachments/assets/f4396c67-f098-4fe6-944b-a42be0e88561" />

The generation parameters are exactly the same as in the [Model Settings](https://github.com/habster-code/persona-engine/wiki/Core-Workflows/_edit#model-settings) window, with the exception of two text fields:
* **Positive Prompt** – describes what the generated world should contain or focus on (theme, genre, key elements, mood).
* **Negative Prompt** – specifies what should be avoided in the generated text (unwanted topics, styles, or content).

<img width="547" height="295" alt="image" src="https://github.com/user-attachments/assets/33a58701-f13b-428f-8ef8-908bfd8d8b99" />

_World Settings - Model parameters_

The description is saved to **WorldInfo.txt** in the `Assets/StreamingAssets` folder.

## 👥Characters Settings
### 👤Characters Description
The Characters Settings window lets you add as many character blocks as you need — each block represents a single character.

A standard block contains:
* **Name** - text field for character's name.
* **Character Description** - free-form text field for character's full description (background, personality, appearance, etc.).
* **Triggers** - keyword-reaction pairs. When the player mentions a **Keyword**, the LLM will adjust its behavior according to the corresponding **Reaction**. A character can have an unlimited number of triggers.

<img width="575" height="566" alt="image" src="https://github.com/user-attachments/assets/3f332320-fd66-421e-9a98-2e104f109538" />

_Characters Settings window - Character block_

All saved character data is placed in the folder:
`Assets/StreamingAssets/CharactersData/character_name/character_name.json`

You can delete characters and their triggers directly from the same window. Deleting a character will also remove its entire folder.

### ✏️Customizing Character Fields
If the default fields are not enough, you can add your own by clicking the **"Customize Fields"** button.  

1. Click **"Add Field"** to create a new field.
2. Enter **name** of the field and select **type**.
> Each field must be given a meaningful name that reflects its purpose for your convenience.
3. Click **"Apply & Close"** to save them to the character block and close this window.

<img width="596" height="478" alt="image" src="https://github.com/user-attachments/assets/d3a42d65-1c31-40ce-9799-238e25c91b32" />

_Customize Character Fields window_

The following field types are available:

* **TextLine** – a single line text input.
 
* **TextArea** – a multiline text area for longer content.  
* **Integer** – a whole number input.  
* **Float** – a decimal number input.  
* **Toggle** – a checkbox (on/off).  
* **Dropdown** – a drop‑down list (comma‑separated).  
* **Radio Button** – a group of radio buttons (comma‑separated).

Added fields can be removed by clicking the ❌ button. 

You can add as many custom fields as you need.