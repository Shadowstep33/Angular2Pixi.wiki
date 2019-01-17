To use the AssetService, appropriately inject it into your component. You may then use the member variable AssetService.loader as you would the [Pixi.loaders.Loader](https://pixijs.download/v4.3.5/docs/PIXI.loaders.Loader.html). 

## Member Variables
```
  loader = new PIXI.loaders.Loader();
  loading = false;
  assets_loaded = false;
  callbacks = {};
```

## Member Functions
```
  registerCallback(id, fn) //Adds a callback for when a resource loads
  deregisterCallback(id) //Remove previously added callback
  runCallbacks() //Execute all callbacks
  loadAssets() //Begin loading process
  getFramesFromSpriteSheet(texture, colX, colY, rowStart): Array<PIXI.Texture> //create array of frames from spritesheet (texture)
```

# Examples

## Load an Asset
```
constructor(
assets: AssetService
){
  assets.loader.add('./assets/bunny.png');
  assets.registerCallback('initialLoad', () => { console.log('Stuffs done loadin yall'); });
  assets.loadAssets();
}
```

AssetService.loadAssets will load all the assets registered on AssetService.loader and will set the boolean flags AssetService.assets_loaded and AssetService.loading appropriately. It will also run any callbacks you have set once all assets are complete. You may add callbacks using the following function from AssetService:

## Callback on asset loaded
```
  registerCallback(id, fn){
    this.callbacks[id] = fn;

    //If assets are loaded, run callback but delete callback
    if(!this.loading && this.assets_loaded){
      fn();

      this.deregisterCallback(id);
    }
  }
```

Callbacks are automatically deregistered after they run. If you need to conditionally remove a load callback, you can use 

## Remove (previously registered) callback
```
deregisterCallback(id)
```
