## Module structure
The game is built in different modules for:
1. Decide at boot time whether to load VR, Flat, or other integrations (Adapter pattern)
2. Overwrite prefab logic. (e.g. Unity-Core/*/oCItem.prefab can be overwritten by Unity-VR/*/oCItem.prefab based on active module)

Current structure:
```
/Assets
|--- Gothic Unity modules
|  |-- Unity-Core
|    |-- Editor         - Actions to set up Gothic Unity. MenuItem: Gothic
|    |-- Resources      - Resources to load at runtime. e.g. Prefabs.
|    |-- Scenes         - Main scenes
|    |-- Scripts        - C# scripts with core logic. C# Module: Gothic.Core
|  |-- Unity-Flat/
|    |-- Resources      - Overwritten prefabs and other elements to load at runtime.
|    |-- Scripts        - C# Module: Gothic.Flat
|  |-- Gothic1/
|    |-- Scripts        - C# Module: Gothic.G1
|  |-- Gothic2/
|    |-- Scripts        - C# Module: Gothic.G2
|  |-- Unity-Lab/
|    |-- Scripts        - C# Module: Gothic.Lab
|  |-- Unity-Tests/
|    |-- PlayMode       - Integration tests while game is running. C# Module: Gothic.Tests.PlayMode
|  |-- Unity-VR/
|    |-- Editor         - Actions to alter VR context and initialize Hurricane VR. MenuItem: Gothic
|    |-- Resources      - Overwritten prefabs and other elements to load at runtime.
|    |-- Scripts        - C# Module: Gothic.VR
|--- Other modules
|  |-- HurricaneVR      - Installation of HVR (if available). Will be leveraged by Unity-VR module
|  |-- Plugins          - Used for Rider.Flow and other editor plugins if needed locally
|  |-- Resources        - Unused. But Unity is always recreating it ;-/
|  |-- StreamingAssets  - Json configuration for Players to define (e.g.) Gothic installation path after installation
|  |-- TextMesh Pro     - Resources like shaders/sprites to ensure TMP is working properly. (No C# scripts as they're included via package.json)
|  |-- XR               - OpenXR settings
```

### C# modules (.asmdef)
The named Gothic modules leverage Unity's C# modules to define proper dependencies. Please read Unity's documentation for more information: https://docs.unity3d.com/Manual/ScriptCompilationAssemblyDefinitionFiles.html

> [!NOTE]
> If you need to add a dependency to a Unity package/module or another Gothic module, please follow [this guide --> Referencing another Assembly](https://docs.unity3d.com/Manual/ScriptCompilationAssemblyDefinitionFiles.html
).
>
> ![image](https://github.com/user-attachments/assets/5e020637-63de-419f-bbab-be764807d410)


The dependency graph goes like this: Every module depends from Gothic.Core and has no interaction with other Gothic modules.
```
Core
  <- Flat
  <- VR
  <- Lab
  <- Tests
```
