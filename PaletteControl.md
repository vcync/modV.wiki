# modV.PaletteControl()

Palette Control adds a modV Palette Control to a Module's generated control panel.

```JavaScript
var PaletteControl = new modV.PaletteControl({
	variable: 'colour',		/* String: local variable to write input value to.
						   	   Also initiates local variable within Module (in this case
						   	   "this.colour") with the first colour in the 'colours'
						   	   array below */
						   	   
	label: 'Palette', 		// String: label for control
	colours: [				// Array: RGB colour values (0-255) as ints. [RED, GREEN, BLUE]
		[122,121,120],
		[135,203,172],
		[144,255,220],
		[141,228,255],
		[138,196,255]
	],
	timePeriod: 500			/* Integer: the default number of milliseconds to cycle from one
							   colour to the next */
});
```

TODO: mention the handling of Palettes within modV

### PaletteControl.makeNode()

### PaletteControl.getID()

### PaletteControl.getSettings()