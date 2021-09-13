### Glyphs: Font-dependent display variants

Some characters with a specific Unicode code point may be rendered differently. These are called glyphs. You will notice that when you set your web browser to use a different font, for example Arial Unicode MS, or Hanazono, or PMingLiU, even though the code point of the character does not change, these fonts may render the character differently, i.e. show a different glyph. 

For some other characters, variants were encoded in Unicode. This means, different variants of the same character can be represented with different Unicode code points. We compiled an (incomplete) list of these characters on the [異體字 Yi ti zi (variant characters)](https://github.com/exc-asia-and-europe/ecpo/wiki/07-Yitizi#%E7%95%B0%E9%AB%94%E5%AD%97-yi-ti-zi-variant-characters) page.

Within the project, we do not specify, which glyph is used for a certain character. We "just" encode the character with correct Unicode code point. 

Examples: 

| code point | character | references |
| -- | -- | -- |
| U+76F4 | 直 | [character on handian](https://www.zdic.net/hant/%E7%9B%B4), [character on glyphwiki](https://glyphwiki.org/wiki/u76f4) |
| U+U690 | 植 | [character on glyphwiki](https://glyphwiki.org/wiki/u690d) |
| U+6B96 | 殖 | [character on glyphwiki](https://glyphwiki.org/wiki/u6b96) |
| U+7F6E | 置 | [character on glyphwiki](https://glyphwiki.org/wiki/u7f6e) |
| U+93F9 | 鏹 | [character on glyphwiki](https://glyphwiki.org/wiki/u93f9) |
| U+6EC7 | 滇 | [character on glyphwiki](https://glyphwiki.org/wiki/u6ec7) |
| U+6168 | 慨 | [character on glyphwiki](https://glyphwiki.org/wiki/u6168) |

### Other

#### Rotated Chinese characters

If individual Chinese characters were rotated in the print, this needs to be recorded. To do so, enclose the character with the `<r>` element and use the attribute `style="transform: rotate(90deg);"`.

Example from jb_3797_1939-04-23_0001to0004, page 4, top column, middle:  
`<r style="transform: rotate(90deg);">表</r>` 

#### Latin characters

If text is written in Latin characters, just enter the Latin script letters as they occur in the original.

If the Latin characters are rotated, enclose the character with the `<r>` element and use the attribute `style="transform: rotate(90deg);"`.

Example from jb_3797_1939-04-23_0006to0007, page 7, center:  

```
舞步者，<r style="transform: rotate(90deg);">Lamb<lb/>
ath Walk</r>爲一男<lb/>
```

See also [Issue #71 "Western characters within Chinese text"](https://github.com/exc-asia-and-europe/ecpo/issues/71).


### Links

To check for additional information about individual characters, you may find these links interesting:

[漢典 / 汉典](https://www.zdic.net/) "Han dian" (mainland China) provides a lot of information on individual characters

[全字庫](https://www.cns11643.gov.tw) "Quan zi ku" (Taiwan) provides a lot of information on individual characters

[GlyphWiki](https://glyphwiki.org/) Great to check for glyphs of a character/code point

[Ishida's Unicode Converter](https://r12a.github.io/app-conversion/) gives you a large number of different encodings of whatever you enter

[codepoint search](https://www.fileformat.info/info/unicode/char/search.htm) enter character to find its code point
