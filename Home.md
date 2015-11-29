as with all things code, one thing leads to another.
In this case, wanting to output lager, non blocky fonts with Adafruit_GFX led me to use Adafruit_mfGFX which left me wanting for my national German Characterset, namely äöüÄÖÜ and ß. 
After experimenting a bit with TheBitFactory, the windows tool used to make the mfGFX fonts, I was rather dissatisfied with what I could do with it (which may be a lot less than what it can do) and seeing that it hasn't been updated in a long and it being Windows and ... Well, I decided I'd set out on an open source route and made a small program that uses FreeType to convert basically any font that FreeType can raster into a format that is similar albeit not the same as the mfGFX font.

``` c
 /*
   * Anatomy of an ft-char
   *
   * the construction and metrics are mainly directly taken from the FreeType definitions of a glyph
   *
   *
   *               +----------------------------+
   *			   |							|
   *			   |	          ____yMax		|
   *               |	  ###### #				y
   *               |	 #      #				A
   *               |   +#        #|				d
   *               |   | #      # |				v
   *			   |   | ######   |				a
   *               |   |  #       |				n
   *	origin --> +---+---#####--+---+-		c
   *	           |   | #      # |   |			e
   *               |  /   ######__/___yMin		|
   *	          xMin           /    |			|
   *			   |		 xMax     |			|
   *               +------xAdvance----+---------+
   *
   *	Spacing from one character to the next				:	xAdvance
   *	Spacing from start of character cell to character	:	xMin
   *	Width of actual character							:	xMax - xMin
   *	Height of actual character							:	yMax - yMin (beware: yMin below base line is 
   +															negative!)
   *	Spacing from one line to the next					:   yAdvance
   *
   *    character packing in bitmap array: 
   *		Lines are padded to the next full byte (nine bit wide characters take up 16 Bits etc)
   *		Columns are not padded
   *		every character takes up (xMax - xMin)%8 * (yMax - yMin) bytes
   *		
   *	when writing code using Adafruit_ftGFX ft fonts, you need to be aware of the differing anchor point: 
   *	it's not the top left pixel of the character cell, but the leftmost pixel of the baseline.
   *	the advantage is that all correctly constructed fonts will always sit correctly on the baseline.
   *	the disadvantage is that you may have to observe the yMax value to place text correctly in a cell.
   *
   *	ToDo: provide a function that returns the y offset for the baseline for a selected font
   *	ToDo: find a way to figure out the overall cell size (above and below the baseline) and absolute max 
   *	height of a charset
   *
   *	Drawing:
   *	fill the cell to be inhabited by the character
   *	draw bitmap (should be doable with "drawBitmap()" with 
   *		x=Cursor_x+xMin;
   *		y=Cursor_y-xMax;
   *		w=xMax-xMin;
   *		h=yMax-yMin;
   *		bitmap=*(font start + offset)
   *
   *	icrement cursor_x by xAdvance
   *
   *	The fields are defined in 
   *    typedef struct _FontDescriptor {
   *		int8_t       xMin;
   *		int8_t       xMax;
   *		int8_t       yMin;
   *		int8_t       yMax;
   *		int8_t       xAdvance;
   *		int8_t       yAdvance;
   *		uint16_t     offset;
   *		uint16_t     unicode;
   *		} FontDescriptor;
   *
   */
```