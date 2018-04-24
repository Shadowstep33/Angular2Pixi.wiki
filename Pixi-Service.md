**WIP for v0.3**

The Pixi Service provides a factory for managing the [Pixi.Application](https://pixijs.download/v4.3.5/docs/PIXI.Application.html). In general, the PixiService is in the middle of being slimmed down (as is the rest of A2P). There are some member variables for loading assets and keeping track of size and resolution which are made redundant by the existence of the Asset Service and the Pixi.Application itself (respectively). 

In general, the PixiService should be a simple way to initialize the Pixi.Application and animation loop. As the Pixi.Application has it's own renderer member variable, this is the justification for doing away with the RendererComponent that existed in A2P < v0.2. Pixi.Applications renderer is currently being utilized in A2P.

Pixi.Application also has a member variable stage, but this is not being used yet so I advise you to use PixiService.worldStage as your top level container for now.

PixiService has an init function which will start up the application and the animation loop. It's call signature is as follows:

```init(width: number, height: number, el: HTMLCanvasElement)```

This will initialize the Pixi.Application and the animation loop. PixiService also has the member variables:

```

  anim_loop_callbacks = [];
  to_render = [];
```

Which are utilized as follows:


```
      for(let s in this.to_render)
        this.to_render[s].update(deltaTime);

      for(let c in this.anim_loop_callbacks)
        this.anim_loop_callbacks[c]();
```

These are provided in case you need to have custom update functions or callbacks occur every tick of requestAnimationFrame, but they may be deprecated later in favor of just allowing Pixi to do what it does best. To create custom update functions, you would just override the update function of any Pixi object that inherits from Pixi.DisplayObject. More research is needed on this topic.