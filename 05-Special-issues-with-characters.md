### Font-dependent display variants

Some characters can show differently according to the font used. Some fonts use the code point of the normalized version, some not.

Example: 
Character U+76F4 直, which can also be displayed like `⿺𠃊𥃭`, e.g. when using the I.Ming font.


If these characters appear in the text, always indicate, which version is in the paper. To do so, use “Ideographic Description Characters” (IDS) to describe the characters within a comment.

Example: 

`直 <!-- character shows font-dependent variations, char found here: ⿺𠃊𥃭 -->`

`植 <!-- character shows font-dependent variations, char found here: ⿰木⿺𠃊𥃭 -->`

If the same character appears multiple times in the same fold, you can use an abbreviated form after the second occurrence: `<!-- ⿰木⿺𠃊𥃭 -->`

### Other

#### Rotated characters

If individual characters were rotated in the print, enter the character in its regular form and add a comment (rotation degrees always assume clockwise rotation).

Example:  
![](https://raw.githubusercontent.com/exc-asia-and-europe/ecpo-full-text/main/wiki_images/morphology_after_opening.png)
![](https://raw.githubusercontent.com/exc-asia-and-europe/ecpo/main/wiki-images/rotated_char_in_text-jb_3795_1939-04-21_0001to0004_p4.png)

`華 <!-- character 華 rotated by 90 degrees -->` 

