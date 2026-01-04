## Software architecture

Our game is leveraging four main namespaces/layers:
1. Model - Data handling
2. Domain - Business rules
3. Service - Orchestration
4. Adapter - Unity integration layer

![Software layer](https://raw.githubusercontent.com/wiki/Gothic-UnZENity-Project/Gothic-UnZENity/_plantuml/software-architecture.png)


### Dependency Injection
Services and Domains are loaded via Dependency Injection via [Reflex framework](https://github.com/gustavopsantos/Reflex).

Injections are done in two major ways:
1. via [Inject] element on a property. (Use this mainly, as it's the shortest way to inject a dependency)
2. Via Constructor (If you need a property being injected right at constructor time.)

```c#
public class MyClass
{
    [Inject]
    private IMyInterface _dependency1;
    
    public MyClass(AnotherDependency dependency2)
```

**Hints:**
1. Reflex works on Unity's MonoBehaviour events. It will inject all dependencies for MonoBehaviours only.
2. A non-MonoBehaviour class can still inject its own dependencies, if it's created via Reflex inject as well. (e.g., Service injects Domain object). If you have a class constructed with _new()_, you won't get DI automation.
3. Each Scene needs to have a SceneScope.component attached somewhere to trigger Reflex' auto-inject workflow on scene's GameObjects.
4. If you want to have DI automation for an instanciated Prefab, we need to add _GameObjectSelfInspector_.component to it. Then at _Awake()_ time, the MonoBehaviours will get injections.
5. If you instanciate a POCO (plain old C# object) via new(), then you need to Inject it's dependencies on demand. This can be done by calling Inject() which is an exension for all C# objects. Example: `new SomeObject().Inject()`
6. If - and this should never happen ;-) - you need to have a static class which has obviously no new() or instance.Inject() capabilities, then you can also inject an instance by calling `DIContainer.Resolve<T>();`

## Log handling

We leverage [Uber Logger](https://github.com/bbbscarter/UberLogger) as a structured approach to categorize logs.
Uber Logger is a wrapper around Debug.Log*() and is only activated on Editor builds. It's deactivated in builds automatically
(or better: It's performance consuming Console/Debug view is disabled in builds):
`#define  ENABLE_UBERLOGGING` which is not set in release builds by default.

```c#
// Logs created based on Categories/Modules
Logger.Log(string, LogModule);
Logger.LogWarning(string, LogModule);
Logger.LogError(string, LogModule);

// These logs will never show up inside a non-Development build as they are split out by the compiler.
// Use it for reoccurring and fps-consuming logs.
Logger.LogEditor(string, LogCat);
Logger.LogWarningEditor(string, LogCat);
Logger.LogErrorEditor(string, LogCat);

// Category/Module filter for logs inside Uber Console
public enum LogCat
{
    Ai,
    Animations,
    Dialog,
    DxMusic,
    Npc,
    PreCaching,
    ZenKit,
    ZSpy,
    [...]
}
```

In the background, all the logs, pushed to these functions are handled by:
1. _Uber Logger_ to display them in Uber Console
2. _Unity Debug.Log*()_ itself to display them on Unity Console
3. _FileLoggingHandler_ to store them in our UnZENity.log file

> Hint: You can still use Debug.Log*() which will then be handled by Uber Logger as uncategorized (_No Channel_) and can't be separated
during debug sessions.

Uber Logger Console can be activated via _UnZENity --> Debug --> Uber Console_
![Uber Console example](https://raw.githubusercontent.com/wiki/Gothic-UnZENity-Project/Gothic-UnZENity/_images/Uber-Console-example.png)

## Q&A

**Q: There are multiple sources of Configuration files (Gothic.ini, GothicGame.ini, GameSettings.json, DeveloperConfig.ScriptableObject). How do I access them?**  
A: There's a single source of truth to access all Configurations. Basically call `GameGlobals.Config.*` to access the defined data classes (.Gothic, .GothicGame, .Root, .Dev).

**Q: What is the default font size?**  
A: We chose 12 as the TMP_Text font size for Gothic UI texts. This is based on a small UI element which will otherwise break text _Menu.d -> INSTANCE MENU_ITEM_DAY(C_MENU_ITEM_DEF)_ 
