UKAPI is the API that is exposed through the UMM namespace and has some niche uses. If you want to see what UKMod exposes, check out the corresponding page. All methods in this page can be accessed by through the static class `UKAPI`.

# Common Asset Bundle
ULTRAKILL tries to load an asset bundle at runtime, located at "ULTRAKILL\ULTRAKILL_Data\StreamingAssets\common", which stores most of the game's assets. Due to ULTRAKILL continuously keeping this bundle loaded, it can be hard to access the contents of it. UMM exposes two methods that load from this bundle.

`public static object LoadCommonAsset(string name)`

Tries to load an Ultrakill asset from "ULTRAKILL_Data/StreamingAssets/common", note that `name` must include a file extension (i.e. .prefab, .asset).
Returns an asset from the common asset bundle if found, otherwise null.

`public static AssetBundleRequest LoadCommonAssetAsync(string name)`

Tries to create a Ultrakill asset load request from ULTRAKILL_Data/StreamingAssets/common, note that this request must be awaited, and must include a file extension on `name` (i.e. .prefab .asset).
Returns a new `AssetBundleRequest` for your item.

# Cybergrind Submission
Some mod authors might make mods that affect the Cybergrind experience in an unfair way, and as such UMM offers ways for said authors to disable/enable Cybergrind score submission through a reason system.

`public static void DisableCyberGrindSubmission(string reason)`

Disables Cybergrind score submissions, provided a `reason` to disable them. Note that these reasons are stored in a list, note that if the list already contains said `reason` it will not be added.

`public static void RemoveDisableCyberGrindReason(string reason)`

Removes a Cybergrind disable `reason` if found, Cybergrind score submissions will only be enabled if there aren't any reasons to disable it.

`public static bool CanSubmitCybergrindScore`

Checks if Cybergrind score submissions are enabled (if there are 0 reasons to disable Cybergrind score submissions).

# Miscellaneous
`public static void Restart()`

Restarts ULTRAKILL using Steam.

`public static ModInformation[] AllModInfoClone`

Returns a list of all `ModInformation` of all found mods, even if they aren't loaded.

`public static ModInformation[] AllLoadedModInfoClone`

Returns a list of all `ModInformation` of all loaded mods.