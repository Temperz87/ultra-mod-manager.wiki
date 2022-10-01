UKAPI is the API that is exposed through the UMM namespace and has some niche uses. If you want to see what UKMod exposes, check out the corresponding page. All methods in this page can be accessed by through the static class `UKAPI`.

# Common Asset Bundle
ULTRAKILL tries to load an asset bundle at runtime, located at "ULTRAKILL\ULTRAKILL_Data\StreamingAssets\common", which stores most of the game's assets. Due to ULTRAKILL continuously keeping this bundle loaded, it can be hard to access the contents of it. UMM exposes two methods that load from this bundle.

`public static object LoadCommonAsset(string name)`
Tries to load an Ultrakill asset from "ULTRAKILL_Data/StreamingAssets/common", note that `name` must include a file extension (i.e. .prefab, .asset).
Returns an asset from the common asset bundle if found, otherwise null.

`public static AssetBundleRequest LoadCommonAssetAsync(string name)`
Tries to create a Ultrakill asset load request from ULTRAKILL_Data/StreamingAssets/common, note that this request must be awaited, and must include a file extension on `name` (i.e. .prefab .asset).
Returns a new `AssetBundleRequest` for your item.

