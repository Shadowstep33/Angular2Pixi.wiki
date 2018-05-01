This is the main player of a2p. It allows you to add sprites to a container. It is suggested for more complex and custom needs to extend this component. Currently, SpriteComponent comes supplied with some built in convenience functions for common animations and actions. 

# Member Variables 

```
//Callback for click/tap event
  @Input() handleClick = null;

//URL for sprite to display
  @Input() imgUrl: string = '';

//Frame id for sprite to display (for preloaded assets)
  @Input() frameName: string = '';

//Scale of sprite
  @Input() scale: number = 1;

//Anchor of sprite
  @Input() anchor = { x: 0.5, y: 0.5 };

//Anchor of text
  @Input() tAnchor = { x: 0.5, y: 0.5 };

//Font family name (should text input be added)
  @Input() font: string = "Arial";

//Whether sprite is clickable
  @Input() interactive: boolean = true;
  
//x position of sprite
  @Input() _x: number = 0;

//x position setter
@Input() set x(val: number) 

//x position getter
get x(): number 

//y position of sprite
@Input() _y: number = 0;

//y position setter
@Input() set y(val: number) 

//y position getter
get y(): number
	
//Text string to display
  @Input() text: string = '';

//Container to add sprite to
  @Input() container: PIXI.Container = null;

//Animation to use ('hover' | 'explode')
  @Input() anim: string = '';
  
//Stage created to house sprite
  spriteStage: PIXI.Container;

//Sprite created if text is supplied
  textSpr: PIXI.Text = null;
  
//Sprite object itself
  spriteObject: PIXI.Sprite = null;
```

# Component Functions 

```
//Add sprite and text (if applicable) and interaction
  init(){

//Create the sprite
  addSprite(img){

//Position the sprite
  positionSprite(){

//Add text (won't do anything if text = '')
  addText(text){

//Add click/tap
  addInteraction(cb){

//Slow hovers a sprite on loop
  slowHover(){

//Tween sprite up
  hoverUp(){

//Tween sprite down
  hoverDown(){

//Scale a sprite up and fade it
  explodeOut(){

//Remove sprite from parent
  ngOnDestroy(){
```

# Example

```
	<sprite
		[x]="0"
		[y]="0"
		scale="1"
		imgUrl="./assets/image.png"
		[container]="yourContainer"
		anim="hover"
	></sprite>
```