### Quickreference
There are a number of special characters used in *Jingbao* which are not immediately available on your keyboards.
The general principle is to use double-width characters whenever these are available, whitespace where it is used to order the text should be ideographic (double width) not single:
-    correct: `︖`
-    false: `?`

Here is a table for quick reference, or copy-pasting. 

| codepoint | character | name |
|--|--|--|
| U+3000 |　| IDEOGRAPHIC SPACE |
| U+3007 |〇| IDEOGRAPHIC NUMBER ZERO |
| U+25c0 |◀| BLACK LEFT-POINTING TRIANGLE |
| U+25b6 |▶| BLACK RIGHT-POINTING TRIANGLE |
| U+25B2 |▲| BLACK UP-POINTING TRIANGLE    |
| U+25BC |▼| BLACK DOWN-POINTING TRIANGLE |
| U+FF0C |，| FULLWIDTH COMMA |
| U+3001 |、| IDEOGRAPHIC COMMA |
| U+3002 |。| IDEOGRAPHIC FULL STOP |
| U+FF1F |？| FULLWIDTH QUESTION MARK |
| U+FF01 |！| FULLWIDTH EXCLAMATION MARK |
| U+FF1A |：| FULLWIDTH COLON |
| U+FF1B |；| FULLWIDTH SEMICOLON |
| U+2015 |―| HORIZONTAL BAR |
| U+2025 |‥| TWO DOT LEADER |
| U+2026 |…| HORIZONTAL ELLIPSIS |
| U+22EF |⋯| MIDLINE HORIZONTAL ELLIPSIS |
| U+2027 |‧| HYPHENATION POINT |
| U+300E |『| LEFT WHITE CORNER BRACKET |
| U+300F |』| RIGHT WHITE CORNER BRACKET |
| U+300C |「| LEFT CORNER BRACKET |
| U+300D |」| RIGHT CORNER BRACKET |
| U+303B |〻| IDEOGRAPHIC ITERATION MARK |
| U+25C7 |◇| WHITE DIAMOND |
| U+2605 |★| BLACK STAR |
| U+25D8 |◘| INVERSE BULLET |
| U+23FA |●| BLACK CIRCLE |
| U+29BF |⦿| CIRCLED BULLET |
| U+25C9 |◉| FISHEYE |
| U+4E8 |Ө| CYRILLIC CAPITAL LETTER BARRED O |



There's a usable website (of traditional Chinese) for you to check the character and its Unicode code point and also reversely: 
[unicode-ascii-ansi](https://www.ifreesite.com/unicode-ascii-ansi.htm), alternatively (with many more output forms) see Mr. Ishida's [Unicode code converter](https://r12a.github.io/app-conversion/)


Lastly, we use a special entity reference for unreadable characters, these will not display a normal character with any fonts you have on your computers. Feel free to create an inline comment with further info as in the following example where two illegible characters occurred inside a paragraph. 

```xml
<p>
<!-- This is illegible could be 漢字 -->
漢字漢字&gaiji;&gaiji;漢字漢字<lb/>
</p>
```