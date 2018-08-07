As I write the 2.0 Plugin and Module formats, I feel Layers also update to a loose Object structure.

```JavaScript
{
  /**
   * Name of the Layer
   * @type {String}
   */
  name: 'Layer',

  /**
   * Position of the Layer
   * @type {Number}
   */
  position: 0,

  /**
   * The draw order of the Modules contained within the Layer
   * @type {Array}
   */
  modules: [
    'Module Name',
    'Another Module Name',
    'Waveform',
  ],

  /**
   * Indicates whether the Layer should be drawn
   * @type {Boolean}
   * @name Layer#enabled
   */
  enabled: true,

  /**
   * The level of opacity, between 0 and 1, the Layer should be muxed at
   * @type {Number}
   * @name Layer#alpha
   */
  alpha: 1,

  /**
   * Indicates whether the Layer should inherit from another Layer at redraw
   * @type {Boolean}
   * @name Layer#inherit
   */
  inherit: true,

  /**
   * The target Layer to inherit from, -1 being the previous Layer in modV#layers,
   * 0-n being the index of another Layer within modV#layers
   * @type {Number}
   * @name Layer#inheritFrom
   */
  inheritFrom: -1,

  /**
   * Indicates whether the Layer should render using pipeline at redraw
   * @type {Boolean}
   * @name Layer#pipeline
   */
  pipeline: false,

  /**
   * Indicates whether the Layer should clear before redraw
   * @type {Boolean}
   * @name Layer#clearing
   */
  clearing: false,

  /**
   * The {@link Blendmode} the Layer muxes with
   * @type {String}
   * @name Layer#compositeOperation
   */
  compositeOperation: 'normal',
}
```