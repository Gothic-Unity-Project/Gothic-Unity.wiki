# Asset Loading & Animations

## Gothic assets loading

We fully rely on ZenKit to import gothic assets. To consume data within Unity (C#) we leverage ZenKitCS as C -> C# interface.

**Meshes**  
Visible assets are called meshes. There are multiple ways from Gothic data to print them on screen.

If you have a name of an object (e.g. HUM_BODY_NAKED0 or CHESTBIG_OCCHESTLARGE) you should try to load it's mesh files in the following order.
1. .mds -> IModelScript - Contains animation and mesh information for animated objects.
2. .mdl -> IModel - Consists of .mdh and .mdm information.
3. .mdh -> IModelHierarchy - Contains bone informations for meshes.
4. .mdm -> IModelMesh - Contains mesh (and optional bone informations)
5. .mrm -> IMultiResolutionMesh - Contains the actual mesh render information.

The named files are tightly coupled within ZenKit. With this correlation:

![ZenKit Mesh/Animation classes and correlation](https://github.com/Gothic-UnZENity-Project/Gothic-UnZENity/assets/20187490/b98e2c9a-7371-4c37-bc31-0bc310cb54cf)

## Prefab usage
We load all Gothic assets at runtime. Nevertheless, Prefabs can come in handy at some times.
Therefore, we implemented a logic to merge GameObject structure including their components via Regex.
Especially used for Vobs.

Example for merging GameObjects from source code documentation at
_AbstractMeshBuilder.TryGetExistingGoInsideNodeHierarchy()_
```c#
/// Example GOs (from a Prefab):
/// BIP01
///   |- BIP01 CHEST_.*_1

/// Example node hierarchy:
/// BIP01
///   |- BIP01 CHESTLOCK
///   |- BIP01 CHEST_SMALL_1

/// Merged GOs:
/// BIP01
///   |- BIP01 CHEST_SMALL_1 - from prefab; but the order changed later, when glued together with new GOs. No issue on that so far.
///   |- BIP01 CHESTLOCK     - from nodes; new
```

## Animation system

As we load assets at runtime, we can't use Unity's Timeline API or Animator (Mecanim) solution. Legacy Animations are possible, but they
don't offer the flexibility we need in terms of layering and blending. We therefore need to create our own Animation system. The following
diagram highlights some related classes and their correlation. They are located inside UnZENity-Core module at GUZ.Core.Animations.
![ZenKit Mesh/Animation classes and correlation](https://raw.githubusercontent.com/wiki/Gothic-UnZENity-Project/Gothic-UnZENity/_plantuml/animation-system.png)

AnimationStates:
![AnimationStates](https://raw.githubusercontent.com/wiki/Gothic-UnZENity-Project/Gothic-UnZENity/_plantuml/animation-system-states.png)

### Root motion handling (deprecated)

Gothic delivers root motions via BIP01 bone. We use this information to leverage
physics based walking.

It includes:
1. BIP01 and sub-bones will be handled by Animation component
2. Inside BIP01 is a Collider/Rigidbody element, which walks with the animation, but physics based (as not directly handled via animation)
3. This Rigidbody's physics based movement (e.g. grounding) is copied to root (on top of BIP01) to provide this change to the whole animated object
4. In the end, the full BIP01 root motion is copied to root, to ensure the animated object isn't snapping back to 0.

![Root motion handling](https://github.com/Gothic-UnZENity-Project/Gothic-UnZENity/assets/20187490/1eed2df8-aec4-452a-a6fe-21a9042c4274)

**Root motion corrections:**
Gothic animations don't necessarily start at BIP01=(0,0,0)
Therefore we need to calculate the offset. I.e. first frame's BIP01 is handled as (0,0,0) and followings will be subtracted with it.
(Otherwise e.g. walking will hick up as NPC will _spawn_ slightly in front of last animation loop.)


## Performance considerations

Based on assessed G1 and G2-NoR data, the following textures are used in both vanilla games
```
PIXELxPIXEL:   G1  G2-NoR

     4x4:     115       9
     8x8:       1       1

    16x4:       1       1
   16x16:      41      37
   16x32:       4       4
   16x64:      13      13
  16x128:       5       5

   32x32:      47      53
   32x64:      18      18
  32x128:       2       2
  32x256:       2       5

   64x16:       2       2
   64x32:       1       1
   64x64:     215     242
  64x128:      18      19
  64x256:       3       7
  64x512:       6       9

  128x16:       2       0
  128x32:       5       3
  128x64:      14      12
 128x128:     237     270
 128x256:      29      53
 128x512:       0       8
128x1024:       0       3

  256x32:      36      30
  256x64:       6       5
 256x128:     217     214
 256x256:     626     717
 256x512:      12      36
256x1024:       0       9
256x2048:       0       2

  512x64:       0       2
512x128:        1       7
512x256:       18      55
512x512:      170     774
512x1024:       0       6

1024x128:       2       1
1024x256:       5       6
1024x512:       8      51
1024x1024:      3      73

2048x256:       0       1
2048x1024:      0       3
```
