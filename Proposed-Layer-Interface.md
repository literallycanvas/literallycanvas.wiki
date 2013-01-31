This document describes the proposed interface for a Layer object. By convention, any method that doesn't have an explicit return value should return the layer object for chaining.

## Properties

### x
The x coordinate in global space of the northwest corner of the layer's bounding box.

### y
The y coordinate in global space of the northwest corner of the layer's bounding box.

### width
The width in global space of the layer's bounding box.

### height
The height in global space of the layer's bounding box.

## Methods

### scale(width, height, anchor)
Scales the layer to the given width and height while staying fixed to the given anchor. The anchor can be one of `north`, `south`, `east`, `west`, `northeast`, `northwest`, `southeast`, or `southwest`.

### translate(dx, dy)
Translates the layer by the given dx and dy. 

### draw(ctx, cached=true)
Draws the layer to the given graphics context. All necessary transformations are already performed, so drawing can be performed in global space. If cached is true, a cached bitmap may be used.