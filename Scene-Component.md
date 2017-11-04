An extensible component that works as a way to manage "scenes" in a game, website, whatever application you are using. Think of them as a collection of containers with baked in tools and convenience functions.

# Member Variables
```
  scale = 1;
  scaleFactor = 1.1;

  //Object to keep track of containers
  layers = {};

  //Central container for layers
  mainStage: PIXI.Container = new PIXI.Container();
	
  //The renderer to use
  @Input() renderer: RendererComponent;

  //Emitter for notifying the outside world when everything is set up and passing a reference to 'this'
  @Output() stageUpdated = new EventEmitter();
  
  //Functions to execute on move
  moveHandlers = {};

  //Functions to execute on click
  clickHandlers = {};
```

# Component Functions

```
//Set up scene by adding mainStage to renderer and layers to mainStage
  init(layers)

//Fade in mainStage
  fadeInScene()

//Fade out mainStage
  fadeOutScene()

//Add functions to be called on click
//eventStr: string - 'move' | 'click'
//id: string - unique identifier of the handler
//fn: function - callback
  registerHandler(eventStr, id, fn)

//Remove functions to be called on click
//eventStr: string - 'move' | 'click'
//id: string - unique identifier of the handler
  deregisterCallback(eventStr, id)

//Trigger click handlers
  stageClick(data)

//Remove all children from containers
  wipe()

//Remove children from containers and remove mainStage from parent
  unload()

//Resize stage on window resize (work in progress as of 11/4/2017)
  @HostListener('window:resize')
  resizeStage()

```