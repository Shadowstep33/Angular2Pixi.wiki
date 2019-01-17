## Member Variables
```

  loader = new PIXI.loaders.Loader();
  app: PIXI.Application;

  ratio = 0;
  starting_width = 0;
  starting_width_of_window = 0;
  starting_height = 0;
  starting_height_of_window = 0;

  renderer: any;
  worldStage: any; //Top level Container all other DisplayObjects get added to
  time = 0;
  last_time = 0;

  anim_loop_callbacks = []; //Executed each frame
  to_render = []; //Only need to add to this array if DisplayObject wouldn't be rendered otherwise
```

## Member Functions
```
  animate(t) //Render loop. Will run through to_render array and anim_loop_callbacks
  appendRenderer(id) //Adds canvas to DOM
  sizeCollection(el, args) //Scales world stage to maintain ratio (must be explicitly called - may get deprecated in v0.7.0)
  init(width, height, el) //Create PIXI.Application and start render loop
```

In general, the PixiService should be a simple way to initialize the Pixi.Application and animation loop.

Pixi.Application has a member variable stage, but this is not being used yet so I advise you to use PixiService.worldStage as your top level container for now.