This document describes the proposed public API for LiterallyCanvas Core. By convention, any method that doesn't have an explicit return value should return the canvas object for chaining.

## Layers

### layers.add(layer, [index])
Adds a new layer to the canvas at the specified index. If no index is provided, the layer is added on top of all existing layers.

### layers.remove(layer)
Removes the given layer from the canvas.

### layers.remove(index)
Removes the layer at the given index from the canvas. This is equivalent to `removeLayer(getLayer(index))`

### layers.get(index)
Returns the layer at the given index.

### layers.each(fn)
Applies the given function across all layers.

## Tools

### tool()
Returns the tool currently being used for the canvas.

### tool(tool)
Sets the tool to be used by the canvas.

## Colors

### color(name)
Returns the color with the given name. By convention, LiterallyCanvas uses 'primary' and 'secondary' for border and fill respectively.

### color(name, value)
Sets the value for the color with the given name.

### color(x, y)
Returns the color at the given x and y coordinate in global space.

## Transformation
### zoom(level)
Changes the zoom level of the canvas to the given level.

### pan(dx, dy)
Translates the canvas the given dx and dy amount.

### transformed(fn)
Returns a function which takes a graphics context as an argument. The returned function translates the graphics context based on the state of the canvas, calls fn(context), then restores the graphics context to its original state.

## Repaint
### repaint(cached = true)
Repaints the canvas. If cached is true, use of cached bitmaps is attempted.

### update(shape)
Repaints the canvas using a cached bitmap, then draws the given shape on top.

## Export

### export([region])
Returns a new HTML5 canvas element with all visible layers rendered to it. If a region is specified, the canvas returned will contain only that region. If a region is not specified, everything will be rendered.

## Events

### on(name, fn)
Adds a listener for a given event.

### List of Events
layer:add  
layer:remove  
layer:scale  
layer:translate  
set:tool  
set:color  
zoom  
pan  
repaint  

## Undo Stack

### undo()
Undo the previous action.

### redo()
Redo the previous undone action.