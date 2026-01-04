## General
In general, normal mods like improved textures or altered Daedalus scripts should work out of the box, as they offer altered versions of existing logic/functionality/data only.

Feel free to install a mod via Spine/Steam Workshop/etc. and test it out.

(Please add your investigations into the [Tested Mods](#tested-mods) section or create an issue if you feel this can/should be supported.)

## Modding Tutorials
Links about common Gothic modding information like how Daedalus works or meshes are set up.

**Visuals/Mesh:**
* (ger) 3dmax information how armor is placed on an NPC mesh (ger): https://www.gothic-editing.de/index_tuts.php?page=tuts_3dsmax_ruestung

## FAQ
**Q: Does UnZENity support .tga textures?**  
A: No, ZenKit can only parse -c.tex. But Gothic itself is creating these files out of .tga the first time they're loaded. Simply user or copy the generated `_work/data/textures/_compiled/*-c.tex` files.

## Tested Mods
The following list offers some data about mods working with UnZENity. The list is non-exhaustive and mods are tested only briefly. Expect further issues during game sessions.

* TBD - Graphical mod, adds high res textures
* TBD - Daedalus update, fixes some bugs during gameplay
* TBD - Total conversion, works without issues. Tested until chapter 2.

## Modding tools

> [!NOTE]
> As of now (2026), there is no implementation about the named tools done. This documentation is future reference only. 

On top of normal mods, there are entries which use Modding tools which highjack into Gothic DLLs and (e.g.) overwrite logic like loading additional DLL files or injecting code changes at memory addresses. A few of them _might_ be supported by UnZENity in the future, a lot won't. The following table gives some hints about what could be possible.


**General**

Whichever mod tool we want to support in the future, we should aim for an implementation based on the following data points:
1. What are famous mods/total conversions leveraging one or multiple of these tools
2. Which capabilities do these mods leverage? (It would be helpful to build a Daedalus parser/checker which will tell us what API calls a mod is actually using before implementing it all)
3. Then pick or leave this mod, document its usage here and implement its mod tools to support the mod/total conversion fully


**ZenKit - Patching .dat files (like Ninja is doing it)**

Gothic can only overwrite a whole .dat file and executes it as a full VM at runtime. ZenKit is doing it alike. Nevertheless, it also offers capabilities to overwrite functions.
In theory, UnZENity could therefore support the following workflow:
![ZenKit patching of Daedalus VMs](https://raw.githubusercontent.com/wiki/Gothic-UnZENity-Project/Gothic-UnZENity/_images/ZenKit-patching.drawio.png)

Beware:
* ZenKit needs to provide a .d -> .dat compiler (not yet finalized afaik)
* Values from different VMs need to stay in sync if used. e.g. VM1 is writing ValueA and calling MethodAB. It's forwarded by C# to VM2 MethodAB which needs ValueA, then we need to have ValueA already on this VM set before the Method call.

**Ikarus**

<img alt="Sektenspinner - Ikarus creator - logo" src="https://forum.worldofplayers.de/forum/customavatars/thumbs/avatar11242_2.gif" width="100px" />

* Release date: ~2010
* Core functionality: A daedalus library for the game Gothic. Exploits the interpreter to allow arbitrary memory access and defines a lot of useful functions for interfacing with the engine.
* Documentation: https://github.com/Lehona/Ikarus/blob/master/Ikarus_Doc.d
* Source code: https://github.com/Lehona/Ikarus
* UnZENity support notes: We need to implement a logic so that certain memory overwrites are supported by us. As of today (2024), ZenKit is experimenting with it. We should see if and how we can leverage its implementation once needed.
* Implementation priority: :white_check_mark: High - low-level Memory overwritings which we might support partially/mostly.


**LeGo**

<img alt="LeGo logo" src="https://forum.worldofplayers.de/forum/customavatars/avatar28709_60.gif" width="100px" />

* Release date: ~2011
* Core functionality: Script extender on top of Ikarus. Provides high-level capabilities of Ikarus memory features.
* Documentation: https://lego.worldofplayers.de/
* Source code: https://github.com/Lehona/LeGo
* UnZENity support notes: As it's an high-level extender on top of Ikarus, we might support its functionalities easier (e.g. API call to write an additional health-bar on screen (LeGo) is easier to reimplement in UnZENity than the memory overwritings (Ikarus))
* Implementation priority: :white_check_mark: High - as it offers well defined high-level functionality which we can reimplement in Unity logic. But we need to be careful: A mod/total conversion leveraging LeGo can also leverage low level Ikarus functionality. We need to check its usage mod-by-mod.


**Ninja**

<img alt="Ninja logo" src="https://github.com/szapp/Ninja/assets/20203034/adff73c7-a449-4a4c-8e80-0540deb67e6f" width="100px" />

* Release date: ~2010
* Core functionality: Ninja hooks into Daedalus loading mechanism to provide overwriting of single Daedalus functions only. Without it, a mod needs to ship a whole new .dat file with Daedalus scripts for one line of change alone.
* Documentation: https://github.com/szapp/Ninja/wiki
* Source code: https://github.com/szapp/Ninja
* UnZENity support notes: Ninja is mostly used on mods-on-top-of-mods. An example is the running feature. If a mod/total conversion recreated the .dat file for game logic, players might install Ninja with an additional .d file to add running support for the hero. If a mod/total conversion is already _major_, it won't need Ninja and rewrite the whole .dat file on its own.
* Implementation priority: :large_orange_diamond: Medium - Depending on players who request certain "mods" on top of other UnZENity supported mods/total conversions.


**Union**

<img alt="Union logo" src="https://www.worldofgothic.de/images/imgmanager/574.png" width="100px" />

* Release date: ~ 2019
* Core functionality: Union is a system to patch and extend Gothic's engine the ZenGin. It allows you to load .dll files - ZenGin extensions created using the Gothic/Union SDK and .patch files - files designed to patch the game's executable. The Union installer also contains the SystemPack a collection of bug fixes and engine edits that improve performance.
* Documentation: https://gothic-modding-community.github.io/gmc/zengin/union/
* Source code: https://gitlab.com/union-framework (API only)
* UnZENity support notes: Union is a Jack of all trades. It means that it overwrites memory and also supports loading of external patches and .dlls. Justifications to skip it's support: extensive overwriting of memory, UnZENity is cross-platform (windows .dll loading won't work on e.g. android), loading external dll files might harm the running system, the API isn't backwards compatible and needs to be altered with Union releases (information is based on discussions with Gothic modding folks).
* Implementation priority: :x: Low - Too complex with too much functionality which needs to be supported.


**System Pack**

<img alt="System Pack logo" src="https://worldofplayers.ru/attachments/30364/" width="100px" />

* Release date: ~ 2019
* Core functionality: Patching Gothic exe(s) and provide support for Windows 10, new resolutions, etc.
* Links: https://www.worldofgothic.de/dl/download_595.htm
* Documentation: n/a
* Source code: n/a
* Suppport hints by UnZENity: No need to be supported. If it changes the .exe and binary .dll's alone, we reimplement it already via Unity.
* Implementation priority: :x: None
