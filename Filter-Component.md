Filter components implement Pixi filters and can be applied to Pixi Containers. Currently, only blur is implemented but this can likely be improved to modularly support all available filters.

# Member Variables
```
//Name of filter type; currently only 'blur' is supported
  @Input() filterName: string = null;

//Pixi.Container to apply filter to
  @Input() container: PIXI.Container = null;

//Object of properties to apply to filter. Reference pixi docs for available options per filter
  @Input() config: any = {};

//The filter itself
  filter: any;

//The index of the filter in the .filters array
  filterIndex: number;
```

# Component Functions
```
//Adds filter to the container
ngOnInit

//Removes filter from container
ngOnDestroy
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