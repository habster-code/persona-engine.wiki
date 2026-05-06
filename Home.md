## About Persona Engine
****Persona Engine**** is a Unity Editor extension and runtime system that brings local large language models (LLMs) into your game. It allows you to generate rich, coherent descriptions of game worlds, create deeply customisable characters, and hold real-time, persistent conversations with them — all powered by GGUF models running entirely on the player’s machine.

No internet. No API keys. No external services.

Whether you’re building a detective mystery, a sprawling RPG, or an interactive narrative, Persona Engine gives you the tools to make your characters truly alive.

## Key Features
* World Generation – Turn a simple prompt into a detailed, coherent world description. Control style and constraints with positive and negative prompts, and let the model craft a setting ready to be used in your game.
* Character Editor – Create and manage characters with standard fields (name, description) and unlimited custom fields (text, numbers, toggles, dropdowns, radio buttons). Add keyword‑triggered reactions that guide the AI’s behaviour during dialogue.
* Dialogue System – A full runtime UI built with UI Toolkit. Start a conversation by clicking on a character; the system loads their JSON definition, any saved history, and generates responses with a typewriter effect. History is automatically saved and restored.
* Model & Backend Management – Select your GGUF model from a dropdown or drag‑and‑drop a new one directly into the editor. Switch between CPU, CUDA 12, and Vulkan backends — the plugin copies the right native libraries and configures them for you.
* Fine‑Grained Generation Control – Adjust temperature, Top‑P, max tokens, frequency/presence penalties, context size, and GPU layers. Toggle “Auto” modes to let the system pick optimal values from the model itself.
* Customisable UI – All interface elements are built with UI Toolkit and can be styled with standard USS (Unity Style Sheets). You can easily match the dialogue panel to your game’s art style.
* Build Optimisation – A pre‑build script automatically removes unused GGUF models from StreamingAssets, keeping your final build small. Only the selected model is included.

## System Requirements