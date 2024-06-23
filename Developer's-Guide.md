<p align="center">
<img src="https://github.com/Gothic-UnZENity-Project/Gothic-UnZENity/assets/20187490/e0dfc27e-02b0-4558-a927-d8163a51205a" alt="Gothic UnZENity Logo left of text 'Developer's Guide'">
</p>

First make sure that your UnZENity installation is working. The setup instructions can be found in [[Player's Guide]].

## Git LFS

The UnZENity repository uses `git lfs`. Please set it up via `git lfs install` to check out binary data (e.g. shared libraries inside `Dependencies`).

## ZenKitCS and ZenKitCAPI

These projects are required if you need to change interface methods for fetching ZenKit data or you want to execute tests for loading Gothic assets.

**Instructions:**
1. Check out [ZenKitCS](https://github.com/GothicKit/ZenKitCS) and/or [ZenKitCAPI](https://github.com/GothicKit/ZenKitCAPI)
1. Check the `README.md` file(s) for build and test instructions
1. If you built a new version, then put the created libraries (`ZenKit.dll`, `zenkitcapi.dll`, `libzenkitcapi.so`) into the UnZENity folder at `Assets/GothicVR/Dependencies`

> [!TIP]
> Latest builds of all three libs are stored in one package at ZenKitCS' repository [GitHub Action page](https://github.com/GothicKit/ZenKitCS/actions)
