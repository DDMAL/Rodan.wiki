# Classifier Interface Documentation

Structural diagram showing generally how all of the objects relate:

## Major use cases.  

"Overhead" description.  

### Name a classifier glyph:
* The symbol name text field sends a message to the classifierGlyphTableView.  
* The classifierGlyphTableView goes through its array controllers and retrieves the selected Glyphs, and WriteSymbolName is called on each Glyph.  The model does the rest of the work:
* * The glyph changes its own name.
* * This field is observed by the glyph's symbolCollection, which is in turn observed by its (top level) GameraGlyphs (a classifier or a pageGlyphs object).
* * The symbol collection removes the glyph from itself.
* * The gameraGlyphs (parent) puts the glyph into the new symbol collection and removes it from the old symbol collection.
* * * The symbol collection is in charge of its own array controller.
* After all the observer pattern stuff done by the model is finished, Ratatosk sends a PATCH to /glyph/id.
* The classifierGlyphTableView tells the table views to reload.  (Note that they are both looking at the same model, so naming a classifier glyph can change the pageGlyphs table view.)

### Name a page glyph:
* Exactly the same sequence as above except it's controlled by the pageGlyphsTableView, which does the following additional thing: 
* The pageGlyphsTableView calls [classifierTableViewDelegate addGlyphs:selectedGlyphs], then the glyph is observed by both views.

## Next tasks 
* delete a glyph (requires API implementation as well)
* zoom buttons
* draw a box on the pageView when a glyph is selected
