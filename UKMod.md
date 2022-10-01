`UKMod` is a class that UMM will look for when injecting mods, all UKMods must have a `UKPlugin` attribute on them, so let's dive into that right now.

# UKPlugin
![devenv_d8ZeNEZ2qu](https://user-images.githubusercontent.com/58375877/193418614-fdb28565-3a6e-4495-927c-fed14ea0f852.png)
`UKPlugin` defines metadata for UMM to use when loading your mod, and features 5 arguments when constructing it. `string name` defines the `modName` to UMM, which is what you see in the Mods menu. `string version` defines the version of the mod, and `string description` is the description, note that these two arguments will also be accessible via a file once cyrgrind.xyz integration is added, and will be made obsolete. `bool allowCyberGrindSubmission` will tlel UMM whether or not to allow Cybergrind score submissions while your mod is loaded, and the modloader will automatically account for this when the mod is unloaded. `bool supportsUnloading` will tell UMM whether or not your mod can be unloaded, note that you have to override `virtual void UKMod.OnModUnload` in order for this functionality to actually work. 

# UKMod
A class that inherits from `UKMod` will be detected by UMM as being a mod, and will be injected into the game. If a `UKMod` doesn't inherit form `UKPlugin`, then the mod will not be loaded. `UKMod` also inherits form `MonoBehaviour`, which gives you access to all Unity functions (such as `Update`, `Awake`, and `Start`.

## Fields

`public string modFolder`

The folder where the mod is, note that a mod in "UMM\UKSoundReplacement\" will have a `modFolder` of "UMM\UKSoundReplacement\".

`public UKPlugin metaData`

Gives you access to a mods `UKPlugin`.

`public UnityEvent OnModUnloaded`

By default this value is equal to `new UnityEvent()`, and is invoked when a mod is unloaded.

## Methods

`public virtual void OnModLoaded()`

Runs once when the mod gets loaded.

`public virtual void OnModUnload()`

Runs once when the mod gets unloaded, note that if you specified that your mod is unloadable, then you must override this method and add your unloading functions here, including unpatching harmony.

## Persistent data
UKMods have access to reading and writing from a save file located at "UMM\persistent mod data.json", there are a lot of functions to handle this data.
