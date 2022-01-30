### 異體字 Yi ti zi (variant characters)

#### Introduction
At the moment, we record characters as they occur in the source with their respective Unicode codepoint. In a number of cases, these characters are less commonly used today. Therefore, we decided to document all the variants we use. Mapping the modern characters to their Republican china counterpart will also be essential for the functionality of the full-text search. 

####  Regulations of Typing 
##### Variants of glyphs  and code points
The Unicode standard is not fully consistent in its encoding of characters. For example, in our sources, the character 靑 (U+9751) is used instead of 青 (U+9752), or 淸 (U+6DF8) instead of 清 (U+6E05). However, other characters with 靑/青 as a component, like 請 (U+8ACB), 情 (U+60C5), or 靜 (U+975C) are only encoded with one code point. In these cases, different fonts may render the characters with other glyphs. In other cases, the variants were encoded with individual code points, like 値 (U+5024) -which is used in our material- and 值 (U+503C), whereas for 直 (U+76F4) this is not the case. 

##### Avoid using "CJK Compatibility Ideographs block"
To limit the confusion, we decided to always use the most accurate code point, except for the special Unicode "CJK Compatibility Ideographs block" (U+F900...U+FAFF). So we will use 令 (U+4EE4) instead of 令 (U+F9A8), because it is part of the Compatibility Ideographs block, even though the latter might visually appear more accurate.  

#### More References
For some more background about character encoding in Unicode, see for example Ken Lunde's "[CJKV Information Processing: Chinese, Japanese, Korean & Vietnamese Computing](https://learning.oreilly.com/library/view/cjkv-information-processing/9780596156114/),"  O'Reilly: 2008 (2nd ed.).  There is also a section in the Unicode FAQ about this subject: [Unicode FAQ #3: If the character shapes are different in different parts of East Asia, why were the characters unified?](https://www.unicode.org/faq/han_cjk.html#3). If you're looking for fonts covering many of the different Asian characters including regional glyph variants, a good starting point is the [List of CJK fonts](https://en.wikipedia.org/wiki/List_of_CJK_fonts) on Wikipedia.

#### Table of Variations

A number of 異體字 *yitizi* appear regularly throughout the newspapers. In most cases, the modern character is incorrect. Therefore, please ALWAYS CHECK, if a Unicode code point exists for the variant form that was common in Republican China. Some examples are shown below.

##### Radical "氵" → "冫" 
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|決| U+6C7A |决| U+51B3 |
|涼| U+6DBC |凉| U+51C9 |
|況| U+6CC1 |况| U+51B5 |
|湊| U+6C4A |凑| U+51D1 |
|淒| U+6DD2 |凄| U+51C4 |

##### Component "為" → "爲"
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|為| U+70BA |爲| U+7232 |
|偽| U+507D |僞| U+50DE |

##### Component "艮" → "皀"
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|即| U+5373 |卽| U+537D |
|節*| U+7BC0 |||
|既| U+65E2 |旣| U+65E3 |
|概| U+6982 |槪| U+69EA |
|暨| U+66A8 |曁| U+66C1 |
|慨*| U+6168 |||
|鄉| U+9109 |鄕| U+9115 |
|嚮*| U+56AE |||

*Note: "節", "慨" and "嚮" only have one code point.

##### Component "真" → "眞"  
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|真| U+771F |眞| U+771E |
|填| U+586B |塡| U+5861 |
|慎| U+614E |愼| U+613C |
|鎮| U+93AE |鎭| U+93AD |
|顛| U+985B |顚| U+985A |
|滇*| U+6EC7 |||
|瞋*| U+778B |||
|直*| U+76F4 |||
|值| U+503C |値| U+5024 |
|植*| U+690D |||
|殖*| U+6B96 |||
|置*| U+7F6E ​|||

*Note: "滇", "瞋", "直", "植", "殖" and "置" only have one code point.

##### Component "青" → "靑" 
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|青| U+9752 |靑| U+9751 |
|清| U+6E05 |淸| U+6DF8 |
|請*| U+8ACB |||
|情*| U+60C5 |||
|猜*| U+731C |||
|靜*| U+975C |||

*Note: "請", "猜", "情" and "靜" only have one code point.

##### Component "丷" → "八"  
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|尚| U+5C1A |尙| U+5C19 |
|兑| U+5151 |兌| U+514C |
|説| U+8AAC |說| U+8AAA |
|脱| U+8131 |脫| U+812B |
|閲| U+95B2 |閱| U+95B1 |
|曾*| U+66FE |||
|益*| U+76CA |||

*Note: "曾" and "益" only have one code point.

##### Component "并" → "幷" 
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|並| U+4E26 |并| U+5E76 |
|并| U+5E76 |幷| U+5E77 |
|屏| U+5C4F |屛| U+5C5B |
|併| U+4F75 |倂| U+5002 |
|瓶| U+74F6 |甁| U+7501 |
|研| U+7814 |硏| U+784F |

##### Component "谷" → "去"
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|卻| U+537B |却| U+5374 |
|腳| U+8173 |脚| U+811A |

##### Component "強" → "强"
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|強| U+5F37 |强| U+5F3A |
|漒*| U+6F12 |||
|鏹*| U+93F9 |||

*Note: "漒" and "鏹" only have one code point.

##### Radical "卩" → "阝" / "阝" → "卩"
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|卹| U+5379 |䘏| U+460F |
|邵| U+90B5 |卲| U+5372 |

##### Component "欶" → "敕"
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|嗽| U+55FD |𠻳| U+20EF3 |
|樕| U+6A15 |𣙙| U+23659 |

##### Component "婁" → "娄"
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|樓| U+6A13 |楼| U+697C |
|數| U+6578 |数| U+6570 |

##### Component "亏" → "亐"/"于"  
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|污| U+6C61 |汚| U+6C5A |
|污| U+6C61 |汙| U+6C59 |
|虧*| U+8667 |||

*Note: "虧" only has one code point.

##### Different changes of radical "力"
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|劫| U+52AB |刼| U+523C |
|坳| U+5773 |㘭| U+362D |
|效| U+6548 |効| U+52B9 |

##### Different arrangements of components 
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|夠| U+5920 |够| U+591F |
|群| U+7FA4 |羣| U+7FA3 |
|啟| U+555F |啓| U+5553 |

##### Change of radicals or components
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|鋪| U+92EA |舖| U+8216 |
|秘| U+79D8 |祕| U+7955 |
|耽| U+803D |躭| U+8EAD |
|熠| U+71A0 |𦒉| U+26489 |
|蠔| U+8814 |𧐢| U+27422 |
|脖| U+8116 |𩓐| U+294D0 |
|穎| U+7A4E |潁| U+6F41 |
|迴| U+8FF4 |廻| U+5EFB |
|婿| U+5A7F |壻| U+58FB |
|覓| U+8993 |覔| U+8994 |
|災| U+707D |灾| U+707E |

##### Subtle differences in writing
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|告| U+544A |吿| U+543F |
|眾| U+773E |衆| U+8846 |
|回| U+56DE |囘| U+56D8 |
|教| U+6559 |敎| U+654E |
|衛| U+885B |衞| U+885E |
|場| U+5834 |塲| U+5872 |
|舉| U+8209 |擧| U+64E7 |
|舉| U+8209 |𦦙| U+26999 |
|幫| U+5E6B |帮| U+5E2E |
|款| U+6B3E |欵| U+6B35 |
|隙| U+9699 |𨻶| U+28EF6 |
|捏| U+634F |揑| U+63D1 |
|廉| U+5EC9 |亷| U+4EB7 |
|專| U+5C08 |専| U+5C02 |
|敘| U+6558 |叙| U+53D9 |

##### With or without component "丶"
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|廈| U+5EC8 |厦| U+53A6 |
|纏| U+7E8F |纒| U+7E92 |
|冤| U+51A4 |寃| U+5BC3 |
|寫| U+5BEB |冩| U+51A9 |

##### Different characters
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|只| U+53EA |祗| U+7957 |
|夠| U+5920 |彀| U+5F40 |

##### Unusual variants (mostly appear in handwriting titles)
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|春| U+6625 |𣊨| U+232A8 |
|風| U+98A8 |凮| U+51EE |
|兒| U+5152 |児| U+5150 |
|爽| U+723D |𠁊| U+2004A |
|藥| U+85E5 |薬| U+85AC |
|孽| U+5B7D |孼| U+5B7C |
|法| U+6CD5 |㳒| U+3CD2 |
|屬| U+5C6C |属| U+5C5E |
|陰| U+9670 |隂| U+9682 |
|話| U+8A71 |䛡| U+46E1 |

##### Characters with "己", "已", or "巳"
| modern character | mc code point | Republican China character | RepChin code point |
|--|--|--|--|
|杞| U+675E |𣏌| U+233CC |

The three characters "己", "已", or "巳" are always mixed up. For example, the character "已" is often mistakenly inserted as "巳", while "己" is input as "已". Please type what is shown in the newspaper, even if it is an obvious mistake in the sentence.

If you find more typical variants, please let us know, so we can expand this list.

###  　　

### Traditional Chinese Characters & Simplified Chinese Characters

#### Those with slight differences
Some characters with slight differences between the simplified Chinese and traditional Chinese versions may be easily overlooked during the typing and editing processes. Some of these characters are shown in the following tables for reference.
| Traditional Chinese character | TradChin code point | Simplified Chinese character | SimpChin code point |
|--|--|--|--|
|內| U+5167 |内| U+5185 |
|羨| U+7FA8 |羡| U+7FA1 |
|隱| U+96B1 |隐| U+9690 |

#### Those with entirely different components
Some characters with entirely different components in the simplified Chinese and traditional Chinese versions are listed below for reference.
| Traditional Chinese character | TradChin code point | Simplified Chinese character | SimpChin code point |
|--|--|--|--|
|聽| U+807D |听| U+542C |
|麼| U+9EBC |么*| U+4E48 |

*Note: 么 (U+4E48) is also a traditional Chinese character that means "small" or "the youngest one".  