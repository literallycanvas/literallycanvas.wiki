This document describes the proposed public API for LiterallyCanvas Core.

## Layers

### addLayer(layer, [index])
Adds a new layer to the canvas at the specified index. If no index is provided, the layer is added on top of all existing layers.

### removeLayer(layer)
Removes the given layer from the canvas.

### removeLayerAt(index)
Removes the layer at the given index from the canvas. This is equivalent to `removeLayer(getLayer(index))`

###getLayer(index)
Returns the layer at the given index.

## Tools

### getTool()
Returns the tool currently being used for the canvas.

### setTool(tool)
Sets the tool to be used by the canvas.

## Colors

### getColor(name)
Returns the color with the given name. By convention, LiterallyCanvas uses 'primary' and 'secondary' for border and fill respectively.

### setColor(name, value)
Sets the value for the color with the given name.

## Transformation
### zoom(level)
Changes the zoom level of the canvas to the given level.

### pan(x, y)
Translates the canvas the given x and y amount.

### transformed(fn, ctx)
Executes the given function after translating the given context based on the position and zoom level of the canvas. After executing the function, the context is restored to its original state.

## Repaint
### repaint(dirty = true, drawBackground = false)
Repaints the canvas. If dirty is false, we will attempt to use a cached bitmap. If drawBackground is true, the background will be rendered a solid color. Otherwise the background will be transparent.

### update(shape)
Repaints the canvas using a cached bitmap, then draws the given shape on top.

## Export

### export(background = false, [region])
Returns a new HTML5 canvas element with all visible layers rendered to it. If background is true, the background will be rendered. If a region is specified, the canvas returned will contain only that region. If a region is not specified, everything will be rendered.

## Events

### on(name, fn);
Adds a listener for a given event.

### List of Events
layerAdded  
layerRemoved  
toolChanged  
colorChanged  
zoom  
pan  
repaint  

## Sampling

### getColor(x, y)
Returns the color at the given x and y coordinate in global space.

## Undo Stack

### undo()
Undo the previous action.

### redo()
Redo the previous undone action.
