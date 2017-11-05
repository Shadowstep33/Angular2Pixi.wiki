# Member Variables 
```
//Ref to canvas element
	@ViewChild('canvas') public canvas: ElementRef;

//Signal to anyone listening renderer is ready
	@Output() rendererReady = new EventEmitter();

//Context of canvas
	private cx: CanvasRenderingContext2D;  

//Callback for when renderer is ready
	@Input() onInit = (() => {
		console.log("Renderer default oninit");
	});

//Height to make the renderer
	@Input() height: number;

//Width to make the renderer
	@Input() width: number;
```

# Component Functions

```
//Initializes pixi app
ngOnInit
```