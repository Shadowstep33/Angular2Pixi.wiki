Note that in main.component we'd have a 
```
	@ViewChild('_r') public _r: ElementRef;
```

to select the #_r element. 

main.html
```
	<renderer #_r [width]="w" [height]="h">
		<home-scene
		[renderer]="_r">
		</home-scene>
       </renderer>
```

homeScene.component.js
```
import { 
	Component, 
	ElementRef, 
	Input, 
	Output, 
	ViewChild, 
	HostListener, 
	EventEmitter 
} from '@angular/core';
import { NavController, ModalController, Modal } from 'ionic-angular';
import * as PIXI from 'pixi.js';

import { SceneComponent } from 'angular2pixi';

@Component({
  selector: 'home-scene',
  template: '<sprite
		[x]="0"
		[y]="0"
		scale="1"
		imgUrl="./assets/bunny.png"
		[container]="layers.background"
	></sprite>'
})
export class HomeSceneComponent extends SceneComponent {

  layers = {
	background: new PIXI.Container()
  };

  moveHandlers = {};  //Functions to execute on move
  clickHandlers = {};  //Functions to execute on click

   constructor(
   ) {
     super();
   }

  ngOnInit(){
    this.initLayers();
    this.initBackground();
	
    this.init(this.layers);
	
    this.renderer.pixi.worldStage.addChild(this.mainStage);	
	
    //Output context to scene to any components listening
    this.stageUpdated.emit(this);
  }

  initLayers(){
	this.layers.background = new PIXI.Container();
	
	console.log("Init homescene layers");
  }

  initBackground(){
	let t = PIXI.Texture.fromImage('./assets/image.png');
	
	let bg = (new PIXI.Sprite(t));
	bg.width = this.renderer.width;
	bg.height = this.renderer.height;

	this.layers.background.addChild(bg);
  }

}
```