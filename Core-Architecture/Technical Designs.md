# Technical Designs

## Scene loading
For the PreCaching and Loading scene, we work with async-await. It provides us a way to skip frames after x amount of WorldMeshes or VobItems being created.

Hint: async is _*not!*_ async as another thread. The way we use it, it's nearly the same as Coroutine. i.e. we just define synchronously when to skip to the next frame.

![SceneLoading](https://raw.githubusercontent.com/wiki/Gothic-UnZENity-Project/Gothic-UnZENity/_plantuml/scene-loading.png)


## Pre-Caching
Without pre-caching, loading the game takes about 30-60 seconds. This is due to the fact, that without pre-caching, we have time-consuming tasks:
1. Load all VOBs inside the whole world (10k elements)
2. World chunks are sliced based on lights on the ground which needs to be calculated
3. TextureArrays are dynamically created, but data needs to be fetched before

As we want to reduce this time, we implemented PreCaching scene. Its mental modal is:
1. We use it to calculate VOB bounds so that we can lazy load them at runtime later. i.e. each VOB is created in the normal game, but only with a LazyLoading component. Once Culling kicks in, we will now lazy load the object.
2. World chunk creation is calculated once in the PreCaching scene. During runtime, we only need to load the data again.
3. TextureArray information is stored in PreCaching scene. i.e. during runtime we still create the texture array, but the calculation about "what's in it" is done initially.

![SceneLoading](https://raw.githubusercontent.com/wiki/Gothic-UnZENity-Project/Gothic-UnZENity/_plantuml/scene-pre-caching.png)

Loading Gothic's world.zen world mesh creation improves from ~45 sec to ~10 sec with this logic.


## General

![General architecture](https://github.com/Gothic-UnZENity-Project/Gothic-UnZENity/assets/20187490/0be86697-79fe-4f4d-aa1f-9c91b61a68f5)

* Creator - Creator handles creation (loading) of objects. (e.g. NpcCreator, VobCreator)
* Manager - Manager handle changes on objects at runtime (e.g. WayNetManager to find WayPoint/FreePoint based on Vector3 position or NpcManager to handle Daedalus calls for checking inventory items)
* Properties - Attached to Prefabs. They will store all properties needed for an object. (e.g. NpcProperties, SpotProperties)


### Daedalus Externals

This section gives a technical overview for understanding how the external Daedalus functions work in the application's context. It is divided in the initialization and the workflow when the game is running.

When the game is booted, the `GUZBootstrapper.LoadGothicVM(gothicDir: string)` call initializes the ZenKit VM. The call looks as follows:

![VM initialization](https://github.com/Gothic-UnZENity-Project/Gothic-UnZENity/assets/20187490/2b671ffa-f82f-4a97-8beb-f82bf66399a7)

As can be seen, the `VmGothicExternals` is GothicVR's internal layer for communicating with the ZenKit VM; which handles the execution of the Gothic Daedalus scripts.

The Daedalus scripting language used by Gothic has a list of external functions that can be called from within each script. These can be used e.g. to spawn NPCs, add items to the inventory or handle dialogs.
These functions have to be implemented by us, so that they can interact with our project's code. For this to work, the ZenKit VM is able to register our own implementations for each function that will be executed when being called from a Daedalus script.
In the above diagram you can see that the `VmGothicExternals` registers each single function with the `RegisterExternal<>("", ...)` method.

When executing the Daedalus scripts, the ZenKit VM will then look up which of our functions is registered for the specific one being called. It will then execute our registered function and pass the `vmPtr` object which can be used to retrieve the function's parameters. The process is being described in the following diagram:

![External function execution from VM](https://github.com/Gothic-UnZENity-Project/Gothic-UnZENity/assets/20187490/147ed4f9-c673-41bb-bee6-261d2171f9b0)

The above call will be executed when the invocation of an external function is found in a Daedalus script while evaluating it in the ZenKit VM.

> *Note*: When no Daedalus function with the same name is explicitly registered, the default handler `DefaultExternal` is called which currently logs the function's name so that missing functions can be easily identified in the game's logs.


### AI handling

Ai consists of two elements:
1. Control logic flow - External functions are executed immediately. (e.g. AI_SetWalkmode(), Wld_IsMobAvailable())
2. Execute an animation - These animations will be put into an ActionQueue and will be executed sequentially. (e.g. AI_GotoWP(), AI_UseMob(), AI_Wait())

```c++
func void ZS_WalkAround	()
{
    AI_SetWalkmode (self,NPC_WALK);  // Execute immediately while parsing
    if (Wld_IsMobAvailable (self,"BED")) // Immediately
    {
        AI_GotoWP (self,self.wp); // QueueAction - Put into Queue and execute sequentially
        AI_AlignToWP (self); // QueueAction
        AI_UseMob (self,	"BED",1); 
    }

    AI_Wait (self, 1); // QueueAction
};
```

QueueActions (animations) can become quite complex (e.g. AI_UseMob() requires 1/ turning to Mob, 2/ walking to Mob, 3/ executing animation on mob).
We therefore put them into Command pattern ([wiki](https://en.wikipedia.org/wiki/Command_pattern)).
It means, that every QueueAction handles it's state on it's own and tells the Queue owner, when it's done and another Action can be triggered.

![Animation](https://github.com/Gothic-UnZENity-Project/Gothic-UnZENity/assets/20187490/ae03b856-17c3-4770-a5a3-bc5b40076d37)

More information about AnimationQueue mechanism at [ataulien/Inside-Gothic - Action-Queue](https://ataulien.github.io/Inside-Gothic/ActionQueue/)

## Fighting



### Hit detection

**Physical detection**  
Fighting in Gothic follows a specific pattern:
1. The current animation needs to be within frames defined in DEF_OPT_FRAME
2. The animation hasn't already hit someone
3. The bone defined in DEF_HIT_LIMB is physically OnTriggerEnter()/OnTriggerStay() during attack window.

This implementation should be enough. It offers performance improvements,
as the Box colliders can be calculated once during mesh creation and stay deactivated until needed during a fight.

**Range detection (For future reference if needed)**  
1. The distance of attacker's BBOX (used from MeshRenderer) and the center of target needs to be within range
   --> Why not using transform.position (center) from both?: A monsters mouth or claws are at the edge, not the center. 
       Therefore, a distance check between the edge and the others center is more precise e.g., for a huge troll's hands
2. The allowed hit distance is calculated by FIGHT_RANGE_BASE + C_ITEM.range/FIGHT_RANGE_FIST

The hit detection is done via Bounds.ClosestPoint(enemy.transform.position) when the current animation allows for hit detection.
A collider's OnTrigger() wouldn't fit here, as the enemy's collider would need to dynamically alter based on "who" is checking
for detection when iterating through all monsters in sight.

**Further improvements to align with original G1 logic**  
1. (TBD) The monster needs to be in focus of attacker to be hit. Otherwise e.g., a horde of Goblins will hit each other when attacking player.



## Additional Features

### Lock picking

Diagram of implemented Lock Picking solution. Interaction class at GUZ.VR.Components.VobItem.VRLockPickInteraction
![ZenKit Mesh/Animation classes and correlation](https://raw.githubusercontent.com/wiki/Gothic-UnZENity-Project/Gothic-UnZENity/_plantuml/vr-lock-picking-sequence.png)
