## GlyphBuilder

    GlyphBuilder(){} => GlyphBuilder

Calling `GlyphBuilder()` will give you a GlyphBuilder. You should call this once for each unique language you're planning to use, save them, and set them up separately.

## GlyphBuilder.addSymbolType(...)

    GlyphBuilder.addSymbolType(ID, symbolType){} => undefined

`ID` is the unique identifier for each symbol type. It's recommended to use an enum for this purpose. `symbolType` is a struct containing everything the GlyphBuilder needs to know about rendering that symbol type. It should contain a member named `drawLogic` which is a function defining how o render that symbol type.

### SymbolType.drawLogic(...)

   SymbolType.drawLogic(symbol, index, data, bounds, isBoundsRequest){} => data

`symbol` - The Symbol to be rendered.
`index` - The 0-indexed integer position of that symbol within its Glyph.
`data` - A struct passed along between each Symbol being drawn within a Glyph during the rendering process.
`bounds` - A struct containing information about the bounds of the rendered Glyph. It is used for determining the size of the surface created for holding the rendered Glyph.
`isBoundsRequest` - A boolean value used to communicate whether the call is only for the purposes of finding the Glyph's bounds. When false, the bounds variable already contains the complete bounds for the final Glyph.

The function returns the modified data struct.

## GlyphBuilder.addSymbol(...)

    GlyphBuilder.addSymbol(name, spriteIndex, imageIndex=-1, symbolType=-1, width=undefined, height=undefined, xMove=undefined, yMove=undefined, xOrigin=undefined, yOrigin=undefined){} => undefined

`name` - The name of the symbol to be added. This also functions as the text used for finding the symbol later from a string.
`spriteIndex` - The index of the sprite containing the visual representation of the symbol.
`imageIndex` - The subindex of the image within the sprite containing the visual representation of the symbol.
`symbolType` - The SymbolType the symbol belongs to.
`width` - The width of the symbol. If not set, defaults to the given sprite's bbox's width.
`height` - The height of the symbol. If not set, defaults to the given sprite's bbox's height.
`xMove` - The distance the drawing cursor should move to the right after drawing the symbol. Defaults to be equal to the width if not set.
`yMove` - The distance the drawing cursor should move to the right after drawing the symbol. Defaults to 0 if not set.
`xOrigin` - The x component of the point around which the symbol rendering is centered. Defaults to the sprite's x-origin if not set.
`yOrigin` - The y component of the point around which the symbol rendering is centered. Defaults to the sprite's y-origin if not set.

## GlyphBuilder.getSymbolType(...)

    GlyphBuilder.getSymbolType(ID){} => SymbolType

Used for retrieving the SymbolType using its ID. (You used an enum for this, right?)

## GlyphBuilder.getSymbol(...)

    GlyphBuilder.getSymbol(name){} => Symbol

Used for retrieving the Symbol using its name. This is usually a string containing the characters which the symbol represents.

## GlyphBuilder.buildGlyph(...)

    GlyphBuilder.buildGlyph
