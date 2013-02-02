This document describes the proposed interface for a Tool object.

## Methods

### begin(x, y, lc)
Called when a user action begins (mouse down). The x and y coordinates of the event are provided in global space.

### continue(x, y, lc)
Called when a user action continues (mouse drag). The x and y coordinates of the event are provided in global space.

### end(x, y, lc)
Called when a user action ends (mouse up). The x and y coordinates of the event are provided in global space.