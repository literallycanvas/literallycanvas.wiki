This document describes the proposed interface for a Layer object. By convention, any method that doesn't have an explicit return value should return the layer object for chaining.

## Methods

### scale(width, height, anchor)
Scales the layer to the given width and height while staying fixed to the given anchor. The anchor can be one of `north`, `south`, `east`, `west`, `northeast`, `northwest`, `southeast`, or `southwest`.

### translate(dx, dy)
Translates the layer by the given dx and dy. 

### draw(ctx, cached=true)
Draws the layer to the given graphics context. All necessary transformations are already performed, so drawing can be performed in global space. If cached is true, a cached bitmap may be used.

### stroke(style)
Sets the stroke style for the layer.

### fill(style)
Sets the fill style for the layer.