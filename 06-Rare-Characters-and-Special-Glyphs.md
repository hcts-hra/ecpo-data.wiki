### Quickreference
There are a number of special characters used in *Jingbao* which are not immediately available on your keyboards.
The general principle is to use double width character whenever these are available, whitespace where it is used to order the text should be ideographic (double width) not single:
-    correct: `︖`
-    false: `?`

Here is a table for quick reference, or copy pasting. 

| codepoint | character | name |
|--|--|--|
| U+3000 |　| IDEOGRAPHIC SPACE |
| U+3007 |〇| IDEOGRAPHIC NUMBER ZERO |
| U+25c0 |◀| BLACK LEFT-POINTING TRIANGLE |
| U+25b6 |▶| BLACK RIGHT-POINTING TRIANGLE |
| U+FF0C |，| FULLWIDTH COMMA |
| U+3001 |、| IDEOGRAPHIC COMMA |
| U+3002 |。| IDEOGRAPHIC FULL STOP |
| U+FF1F |？| FULLWIDTH QUESTION MARK |
| U+FF01 |！| FULLWIDTH EXCLAMATION MARK |
| U+FF1A |：| FULLWIDTH COLON |
| U+FF1B |；| FULLWIDTH SEMICOLON |
| U+25C7 |◇| WHITE DIAMOND |
| U+300E |『| LEFT WHITE CORNER BRACKET |
| U+300F |』| RIGHT WHITE CORNER BRACKET |
| U+300C |「| LEFT CORNER BRACKET |
| U+300D |」| RIGHT CORNER BRACKET |

There's an usable website (of traditional Chinese) for you to check the character and its Unicode code point and also reversely: 
[unicode-ascii-ansi](https://www.ifreesite.com/unicode-ascii-ansi.htm), alternatively (with many more output forms) see Mr. Ishida's [Unicode code converter](https://r12a.github.io/app-conversion/)



Further, a number of 異體字 *yitizi* appear regularly throughout the newspapers. In most cases, the modern character is incorrect. Therefore, please ALWAYS CHECK, if a Unicode code point  exists for the variant for m that was common in Republican China. Some examples:
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|為| U+70BA |爲| U+7232 |
|卻| U+537B |却| U+5374 |
|眾| U+773E |衆| U+8846 |
|回| U+56DE |囘| U+56D8 |
|款| U+6B3E |欵| U+6B35 |
|即| U+5373 |卽| U+537D |
|啟| U+555F |啓| U+5553 |
|夠| U+5920 |够| U+591F |
|值| U+503C |値| U+5024 |
|真| U+771F |眞| U+771E |
|(污| U+6C61 |汚| U+6C5A )|
|(汙| U+6C59 |汚| U+6C5A )|

If you find more typical variants, please expand this list.



Lastly, we use a special entity reference for unreadable characters, these will not display a normal character with any fonts you have on your computers. Feel free to create an inline comment with further info as in the following example where two illegible characters occurred inside a paragraph. 

```xml
<p>
<!-- This is illegible could be 漢字 -->
漢字漢字&gaiji;&gaiji;漢字漢字<lb/>
</p>
```