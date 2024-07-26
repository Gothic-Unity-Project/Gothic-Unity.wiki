<p align="center"><img src="https://github.com/Gothic-UnZENity-Project/Gothic-UnZENity/assets/20187490/285c43fc-16ef-44f8-a4a5-978f01db00ab" alt="Gothic UnZENity Logo left of text 'Player's Guide'"></p>

<p align="center"><a href="#setup">Setup</a> (<a href="#platform-pcvr">Windows</a> | <a href="#platform-pico-4-and-quest-2">Pico 4 / Quest 2</a>) | <a href="#configuration">Configuration</a> | <a href="#how-to-play">Playing</a></p>

## 1. Setup

Before you can start playing, you will need to set up your installation of UnZENity. This page assumes that you have already installed UnZENity on your target device (e.g. a Quest 2) using Unity, the Andoid APK or the Windows installer.

**Supported Platforms**

| Platform | Architecture | Comment |
|----------|--------------|---------|
| PC       | Windows x64  |         |
| PICO 4   | Android x64  |         |
| Quest 2  | Android x64  |         |

### Installing the Game Assets

To comply with the Gothic Modding License, the project does not contain any of the original Gothic game assets. Because of that, you will have to provide the Gothic game data yourself. This process differs between different devices so make sure to choose the right instructions from the sections below. It is assumed that you have a working installation of Gothic on your PC; GOG, Steam or CD installations should all work interchangeably.

---

#### Platform: PCVR</th>

When playing on PC, all you will need to do is point UnZENity to your Gothic 1 installation directory. This can be done by setting the path in the [GameSettings](#configuration). This needs to be done before starting the game.

> [!NOTE]
> The default installation path for the Steam version of Gothic is automatically used, if you don't provide something different. It's location is `C:\Program Files (x86)\Steam\steamapps\common\Gothic`.

> [!NOTE]
> If you want to alter the location of Gothic installation, please make sure you escape your path with double backslashes. e.g. `C:\\MyGames\\Gothic`

Information on where the `GameSettings.json` is located and more about the other settings can be found in the [GameSettings](#configuration) section.

---

#### Platform: Pico 4 and Quest 2

To get the Gothic assets onto your headset you have to copy them to the UnZENity data directory on your headset: `/storage/emulated/0/Android/data/com.GothicUnZENity/files/Gothic1/`. After the copy, the folder should look something like the following. Make sure that the Gothic1's game files are in their own `files/Gothic1` subfolder!

```
/storage/emulated/0/Android/data/com.GothicUnZENity
├── files
|   ├── GameSettings.json (Automatically created during first game start. It's values can be altered.)
|   ├── Gothic-UnZENity.log.txt (Re-created during every game start. Useful for troubleshootings.)
│   ├── Gothic1
│       ├── Data
│       ├── DirectX 8.0
│       ├── launcher
│       ├── Miles
│       ├── Readme.htm
│       ├── Saves
│       ├── system
│       ├── VDFS.CFG
│       └── _work
```

To copy your game files onto your device you can use `adb` (or `SideQuest`). To access your headset's files you have to enable the Developer Mode in your headset's settings.

> [!NOTE]
> The following assumes you have adb installed, the Developer Mode enabled and your headset connected to your PC - if not, see below
> 
> To install `adb` search in your preferred search engine for `how to install adb on <windows/linux>`.
> 
> For enabling the Developer Mode, just search for `how to enable developer mode on <quest 2/pico 4>`.
>
> To connect your headset, use a USB Type-C cable.

Firstly, check if your headset can be reached from your PC with `adb devices`. This should list at least one device; if it shows more than one, make sure to specify your headset in the following commands with `adb -s <ID> ...`.

If your headset is correctly connected, use `adb push <Path to your Gothic dir>/* /storage/emulated/0/Android/data/com.GothicUnZENityProject.GothicUnZENity/files/`.

You can confirm the correct file structure by listing it with `adb shell ls /storage/emulated/0/Android/data/com.GothicUnZENityProject.GothicUnZENity/files/`.
</td>
</tbody>
</table>

## Configuration

The `GameSettings.json` file can be used to modify some of UnZENity's settings.

| Setting                | Location          | Required        | Example                                                   | Description                                                                                                                                                                                                 |
|------------------------|-------------------|-----------------|-----------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| GothicIPath            | GameSettings.json | No | C:\\Program Files (x86)\\Steam\\steamapps\\common\\Gothic | (PCVR only) UnZENity requires a full Gothic1 installation/file-dump at runtime. Name its location here (Windows users: Escape the backslash with `\\`). If not provided, the default Steam installation directory is used. <br>This setting gets ignored on Android (e.g. Pico 4/Quest 2). |
| LogLevel               | GameSettings.json | No              | Warning                                                   | Defines the level of logging that will be saved. Values are: Debug/Warning/Error/Exception.                                                                                                                 |

Where to find the `GameSettings.json`:
* **PCVR:** Location is inside download/installation directory: `.\GVR_Data\StreamingAssets\GameSettings.json`
* **Mobile VR (Quest2/Pico4):** After starting the game for the first time (and/or the file doesn't exist), it will create the `GameSettings.json` file at `/storage/emulated/0/Android/data/com.GothicUnZENityProject.GothicUnZENity/files/GameSettings.json`

# Logging

Where to find the log files?
* **PCVR:** Location directory for the logging file: `C:\Users\%USERPROFILE%\AppData\LocalLow\GothicUnZENityProject\GothicUnZENity\gothicunzenity_log.txt`
* **Mobile VR (Quest2/Pico4):** Location directory for the logging file:`/storage/emulated/0/Android/data/com.GothicUnZENity/files/Gothic-UnZENity.log.txt`

# How to Play
TBD
