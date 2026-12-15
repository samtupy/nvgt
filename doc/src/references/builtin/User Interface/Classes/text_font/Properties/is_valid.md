# is_valid
Whether the font was loaded.

`const bool text_font::is_valid;`

## Remarks:
A font that couldn't be found is still returned, so check this after creating one. While it is false, every method fails, returning false, 0 or null.
