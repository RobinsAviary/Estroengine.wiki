## Textures
# rTexture
## int getWidth()
## int getHeight()

### rLoadTexture(string filename)

### rDrawTextureSection(rTexture* texture, rVector2 position, rRectangle rectangle, rColor tint)

### rDrawTextureReproject(rTexture* texture, rRectangle source, rRectangle target, rColor tint)

### rDrawTexture(rTexture* texture, rVector2 position,

# CPU Textures
***

## Primitives

### void rDrawClear(rColor color)

### rDrawLine(rVector2 pos1, rVector2 pos2, rColor color)

### rDrawRectangle(rRectangle rectangle, rColor color, bool filled)

### rDrawCircle(rVector2 position, float radius, rColor color, bool filled)

### rDrawPixel(rVector2 position, rColor color)
NOTE: DO NOT use this function in large amounts, this is generally not an efficient way to do whatever you're doing. Look into editing the textures directly or simplifying shapes.
