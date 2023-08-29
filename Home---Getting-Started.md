# Quick Links

This is the home of the GlyphBuilder documentation, as well as the Getting Started page. You'll find the 'Getting Started' stuff below, but if you're just looking for a particular bit of info, one of these pages might hold what you're looking for:

* Creating a GlyphBuilder
* Defining a SymbolType
* Adding Symbols to your GlyphBuilder
* Preparing input text for your GlyphBuilder
* Building Glyphs with your GlyphBuilder
* Rendering Glyphs with your GlyphBuilder

# Getting Started

GlyphBuilder is a library for setting up a GlyphBuilder in order to render complex artificial languages. This page will take you through your first steps in setting up the library for use, as well as setting up an example GlyphBuilder complete with two SymbolTypes, a few Symbols, preparing your text, building Glyphs, and rendering those Glyphs.

## Creating a GlyphBuilder

Creating a Glyphbuilder is as simple as making a GlyphBuilder() call. That will return a unique GlyphBuilder.

    glyphBuilder = GlyphBuilder();

This is your GlyphBuilder -- don't lose it. And make sure you call

    glyphBuilder.destroy();

when you're fully done with it, likely in a CleanUp event or something. It can only clean up after itself if it knows when to do so, after all.

## Defining SymbolTypes

A SymbolType is a category of symbol in your language. To use an example (which isn't quite right, but close enough for this), if letters are one SymbolType, the markings above or below them might be a different SymbolType. Each SymbolType has its own internal behavior when being rendered.

For our example, we'll be using two SymbolTypes: one we'll call 'Major' and another called 'Minor'. Major symbols will move our cursor forward as we render, while minor symbols will just add extra strokes to the most recent major symbol.

Each SymbolType needs its own unique ID, and this can be taken care of quite cleanly by using an Enum.

    enum SYMBOLTYPE{
        MAJOR, MINOR
    }

Let's set up our Major SymbolType. We'll pass it its unique ID via the enum, as well as a struct defining how this SymbolType should behave.

    glyphBuilder.addSymbolType(SYMBOLTYPE.MAJOR, {
        drawLogic: function(symbol, index, data, bounds, isBoundsRequest){
            if(index==0){
                data = {
                    majorPos: {
                        x: symbol.xOrigin,
                        y: symbol.yOrigin
                    },
                    minorPos: {
                        x: symbol.xOrigin,
                        y: symbol.yOrigin
                    }
                };
            }
            if(isBoundsRequest){
                bounds.left		= min(bounds.left,	data.majorPos.x - symbol.leftDis);
                bounds.top		= min(bounds.top,	data.majorPos.y - symbol.topDis);
                bounds.right	= max(bounds.right,	data.majorPos.x + symbol.rightDis);
                bounds.bottom	= max(bounds.bottom,	data.majorPos.y + symbol.bottomDis);
            }else{
                draw_sprite(symbol.spriteIndex, symbol.imageIndex, data.majorPos.x, data.majorPos.y);
            }
            data.minorPos.x = data.majorPos.x;
            data.minorPos.y = data.majorPos.y;
            data.majorPos.x += symbol.xMove;
            data.majorPos.y += symbol.yMove;
        }
    });

There's a lot to unpack in that, so let's take it one step at a time. The struct we passed as our second argument to glyphBuilder.addSymbolType() included a drawLogic member, which was a function. This function receives the current symbol being evaluated, the index of that symbol, the data from rendering this glyph so far, the bounds of the render, and whether this call is actually just a request to populate the bounds.

We checked first if the index was 0. If it is, that means we are evaluating the first symbol in the glyph. As such, we'll need to do a bit of work to start off in the right place for rendering. In this case, we are using the xOrigin and yOrigin of the symbol (automatically pulled from the sprite used for the symbol) to determine where to initially set our saved majorPos and minorPos within the data struct. This data struct is passed along to each symbol in turn within the glyph, meaning that the variables within it can be used to keep track of information we need to determine how to render each symbol.

Next, we checked if this was a request for the bounds. If it was, we just need to update the outer edges of the bounds based on the current symbol. If not, we'll leave the bounds alone, instead doing some actual drawing.

Finally, we need to do any further updates to our 'data' based on the symbol we're currently evaluating. Remember, this 'data' struct is retained and passed along to the next symbol in the glyph.

As for _why_ we've manipulated the data struct this way, that's because we're defining the Major symbol type. The Major symbol type in this case behaves in a straightforward way for those who are used to reading left-to-right. Each symbol (or character) pushes the cursor to the right a distance equal to the width of the symbol for future Major-symbolType symbols. For Minor-symbolType symbol, who only care about where the last Major symbol started rather than ended, we're keeping track of that as well.

Let's define a Minor symbolType now:

    glyphBuilder.addSymbolType(SYMBOLTYPE.MINOR, {
        drawLogic: function(symbol, index, data, bounds, isBoundsRequest){
            if(index==0){
                data = {
                    majorPos: {
                        x: symbol.xOrigin,
                        y: symbol.yOrigin
                    },
                    minorPos: {
                        x: symbol.xOrigin,
                        y: symbol.yOrigin
                    }
                };
            }
            if(isBoundsRequest){
                bounds.left		= min(bounds.left,	data.minorPos.x - symbol.leftDis);
                bounds.top		= min(bounds.top,	data.minorPos.y - symbol.topDis);
                bounds.right	= max(bounds.right,		data.minorPos.x + symbol.rightDis);
                bounds.bottom	= max(bounds.bottom,	data.minorPos.y + symbol.bottomDis);
            }else{
                draw_sprite(symbol.spriteIndex, symbol.imageIndex, data.minorPos.x, data.minorPos.y);
            }
        }
    });

Much like the Major SymbolType, the Minor SymbolType's drawLogic definition sets up our data struct if the index was 0. If this is a bounds request, it adjusts the bounds based upon how far the edges of the symbol will extend in each direction. If it's not a bounds request, we draw the actual symbol. Unlike the Major SymbolType, Minor symbols will draw over the last major symbol. We'll use them a bit like accents.

## Adding Symbols to a GlyphBuilder

Now that we have our two SymbolTypes set up, let's actually add symbols. These can be characters, accents, decorations, or even just positional adjustments if you provide them an empty sprite.

    var letters = "a e i o u y b c d f g h j k l m n p q r s t v w x z , .";
    letters = string_split(letters, " ");
    glyphBuilder.addSymbol(" ", SprSampleAlphabet, 0);
    for(var i=0; i<6; i++){
        glyphBuilder.addSymbol(letters[i], SprSampleAlphabet, i+1, SYMBOLTYPE.MINOR);
    }
    for(var i=6; i<array_length(letters); i++){
        glyphBuilder.addSymbol(letters[i], SprSampleAlphabet, i+1, SYMBOLTYPE.MAJOR);
    }

Our little fantasy alphabet treats the letters a, e, i, o, u, and y as if they were just accents added to the _real_ letters, the consonants. But first, we'll make sure it can handle spaces... just in case we need to have a space in the middle of a word. Don't think too hard about that. In any case, we call glyphBuilder.addSymbol(symbolText, sprite_index, image_index, SymbolTypeID) for each symbol we want to add, making use of those handy SymbolType Enums we used earlier.

At this point, if we give our GlyphBuilder one of those letters, it'll know which SymbolType it is, and what rendering logic to use as a result.

## Preparing Input Text for your GlyphBuilder

Our GlyphBuilder is fully set up at this point. Now we just need to give it the text we want rendered. But that text needs to be prepared in a specific way - each glyph (word) we want to render needs to be an array of strings corresponding to the symbols (letters) in it. Keep in mind that your text preparation may look very different from this, but the overall result should be that each glyph requires an array of strings.

    text = [];
    lorem = "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.";
    lorem = string_lower(lorem);
    loremWords = string_split(lorem, " ");
    for(var j=0; j<array_length(loremWords); j++){
        text[j] = [];
        for(var i=0; i<string_length(loremWords[j]); i++){
            text[j][i] = string_copy(loremWords[j], i+1, 1);
        }
    }

Here we've started with some classic Lorem Ipsum in the 'lorem' variable. We make it lowercase, then split into an array of word strings. For each of these words, we create an array of character strings, meaning at the end we have an array of arrays of characters. Which is just a fancy way of saying that we have an array of glyph arrays. And each glyph array has a series of symbol strings in it.

## Building Glyphs with your GlyphBuilder

Let's feed those glyphs into the GlyphBuilder. There's no sense in doing this every time we want to render the glyphs, so we can just get it done once (or whenever the source text changes, if that's something that occurs in your use case.)

    glyphs = [];
    for(var i=0; i<array_length(text); i++){
        glyphs[i] = glyphBuilder.buildGlyph(text[i], loremWords[i]);
    }

We iterate through our array of input text arrays, filling up our array of finished Glyphs in turn. It's worth noting here that we don't actually have to pass along the plaintext version of the words as we did here with the second argument (loremWords[i]) - but if you want to make use of the plain text as we will later, you can do so.

Just like with your GlyphBuilder, make sure you call `.destroy()` on your Glyphs when you're done with them!

## Rendering Glyphs with your GlyphBuilder

When you call a Glyph's .render() function, it will return a surface holding the now rendered glyph. As long as nothing about that Glyph changes, we can keep calling .render(), but it won't have to re-render that surface, saving quite a bit on render time. Since each glyph is comparable to a word, you'll still need to iterate through them, making use of their dimensions to properly space them out. That, or you could use something like JujuAdam's Scribble library to conveniently line them up without getting your hands dirty with the gritty positioning specifics.

    var left = x;
    var top = y;
    var _x = left;
    var _y = top;
    var space = 24;
    var maxWidth = room_width-x*2;
    for(var i=0; i<array_length(glyphs); i++){
        var glyphSurface = glyphs[i].render();
        var width = surface_get_width(glyphSurface);
        var height = surface_get_height(glyphSurface);
        if(_x+width > maxWidth){
            _y += 2*(height+4);
            _x = left;
        }
        draw_surface_ext(glyphSurface, _x, _y, 1, 1, 0, c_white, 1);
        draw_text(_x, _y+24, glyphs[i].plainText);
        _x += width + space;
    }

Since we saved the plainText version of each Glyph, we can handily draw that as well to make comparing the different Glyphs easy. So you can do the same to have 'translations' beneath text, or leave that part off and have a proper language puzzle for your players.