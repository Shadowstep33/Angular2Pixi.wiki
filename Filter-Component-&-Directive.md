Filters implement Pixi filters and can be applied to any Pixi DisplayObject (such as Sprites or Containers). To see a list of the filters available and their options please refer to: https://pixijs.io/pixi-filters/tools/demo/

# Component 
**Currently, only blur is supported as filterName. The FilterComponent will be deprecated in favor of promoting using just the FilterDirective.**

## Member Variables
```
  @Input() filterName: string = null;
  @Input() container: PIXI.Container = null;
  @Input() config: any = {};
  filter: any;
  filterIndex: number;
```

# Member Functions
```
ngOnInit //Adds filter to the container
ngOnDestroy //Removes filter from container
```

# Example

```
		<filter-effect
			[container]="mainStage"
			filterName="blur"
			[config]="{
				blur: 0.5
			}">
		</filter-effect>
```