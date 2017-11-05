# Member Variables 

```

  @Input() handleClick = null;
  @Input() imgUrl: string = '';
  @Input() scale: number = 1;
  @Input() font: string = "Arial";
  @Input() interactive: boolean = true;
  
@Input() _x: number = 0;
@Input()
set x(val: number) {
	this._x = (val) || 0;
	
	// if(this.spriteObject)
		// this.positionSprite();
}
get x(): number {
	return this._x;
}

@Input() _y: number = 0;
@Input()
set y(val: number) {
	this._y = (val) || 0;

	// if(this.spriteObject)
		// this.positionSprite();
}
get y(): number {
	return this._y;
}
	
	
  @Input() text: string = '';
  @Input() container: PIXI.Container = null;
  @Input() anim: string = '';
  
  spriteStage: PIXI.Container;
  textSpr: PIXI.Text = null;
  
  spriteObject: PIXI.Sprite = null;
```

# Component Functions 

```

  init(){


  addSprite(img){


  positionSprite(){


  addText(text){


  addInteraction(cb){


  slowHover(){


  hoverUp(){


  hoverDown(){


  explodeOut(){


  ngOnDestroy(){
```