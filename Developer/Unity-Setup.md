## Unity setup hints
* For local Gothic installation directory, please create file _GameSettings.dev.json_ next inside _Assets/StreamingAssets_. This file is ignored by git and you need to set its values to make the game run in Unity.
* Load scene "Bootstrap" in your Editor. Hit play and you're good to go.
* You can configure the runtime through a _GameConfiguration_ scriptable object (see below).

## GameConfiguration
* One for _Production_ is set by default
* You can create your own by:
  * Navigating to the `Gothic-UnZENity-Core/Resources/GameConfigurations` directory in Unity
  * creating a new _GameConfiguration_ object via `Right Click > Create > ScriptableObjects > GameConfiguration`
  * dragging it into the _"Config"_ inspector-slot of the _GameManager_ scene object
* Can be edited in the inspector by either selecting it in the file view, or double-clicking its field in the Inspector

# Deprecated

## Updating Unity or packages

**Updating _XR Interaction Toolkit_**  
_XRI Default Input Actions.inputactions_ are put from the Samples folder into _Assets/GothicVR/XR Interaction Toolkit/_.
This ensures (e.g.) velocity handling for Climbing ladders persists after updates. Nevertheless, after an update, it needs to be rechecked.

Update hints from Unity: [Starter Assets](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.5/manual/samples-starter-assets.html)

## XRDeviceSimulator --> successor: HVRSimulator
You can play the game with [OpenXR's control simulator](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.4/manual/xr-device-simulator-overview.html).
This enables you to test without setting up your HMD.
It needs to be activated via FeatureFlag _UseXRDeviceSimulator_ and is implemented to run in Editor mode only.

We're using the default controls which are:

| **HMD (No specific controller activated)** | **Left controller** | **Right controller** |
|--------------------------------------------|---------------------|----------------------|
| ![HMD](https://github.com/Gothic-UnZENity-Project/Gothic-UnZENity/assets/20187490/466b679a-a535-40db-a69f-7db84b39d325) | ![Left Controller](https://github.com/Gothic-UnZENity-Project/Gothic-UnZENity/assets/20187490/027eb2e6-9dbe-41c0-baa9-ec889d73307b) | ![Right Controller](https://github.com/Gothic-UnZENity-Project/Gothic-UnZENity/assets/20187490/681f7516-1a83-4e32-9ba2-faf30e1b5514) |


