### Validation

We use a minimal markup schema, to create consistent representations of the texts. 
The schema is located inside our repository.

The schema is also used by travis to validate your files. If you wish to run the tests on your own computers before pushing changes to GitHub you need to consult the documentation for your editor of choice. There is likely going to be a button, or alternatively validation happens continuously during input. 

### Basic Structure

Our schema defines five elements:
-   `<fold>`
-   `<div>` \(division\)
-   `<p>`  \(paragraph\) 
-   `<lb/>` \(line break\)
-   `<pb/>` \(page break\)

#### Fold
All files must have a `<fold>` root element and the mandatory `@xml:id` attribute with the source images file name as id. 

Two other attributes are optional, they will be entered after proof-reading the file contents (i.e. the full text) was successful. Proof-reading editors then enter the date the proof-read was finished in `@lastedit` following the schema ```YYYY-MM-DD``` and the GitHub user-name of the editor in `@lasteditor`.  These two attributes must be entered together.

There can not be any text contents directly in the `<fold>`. On each fold please encode recto-verso pairs in their correct sequence see the [wikipedia entry](https://en.wikipedia.org/wiki/Recto_and_verso) for a full explanation:
![vertical-rl recto-verso](https://upload.wikimedia.org/wikipedia/commons/thumb/f/fa/Recto_and_verso_RTL.svg/1200px-Recto_and_verso_RTL.svg.png) eg.:

```xml
<div type='page' page='verso' n='4'>
  <!-- contents here -->
</div>
```

#### Division
We have seven types of divisions which must be specified as `@type` attribute. You can nest divisions freely. But one division per segment should be the norm. 
-   page
-   article
-   image
-   advert
-   other
-   head (for running head on top of page)
-   margin (for margin)

#### Paragraphs and Lines
Line-breaks need to be encoded, whenever they occur in the document. The last line of a page should have a page-break instead.

We do not mark individual lines, sentences, etc, but paragraphs. A paragraph must appear inside a `<div>` and you should use your own judgment where these begin or end. We want to capture the semantics of the contents, not the visual appearance of the layout. 

#### Writing Modes and Direction
Our sources switch between writing modes and direction freely. XML on the other side only accepts latin style horizontal left-to-right input. This means that you should type the text as it flows in the natural language, but need to capture the [direction](https://developer.mozilla.org/en-US/docs/Web/CSS/direction) and [writing-mode](https://developer.mozilla.org/en-US/docs/Web/CSS/writing-mode) in which it appears on the page using `@mode` and `@dir` attributes. These are modelled after CSS3, so you can consult the CSS documentation for how these work. A very good summary can be found on this page by the [W3C](https://www.w3.org/International/articles/vertical-text/).

Our default mode is `vertical-rl`. Since this is declared as an attribute on a `div` element, all the children of a `div` inherit its parent's attributes. So the following example of a hypothetical centre piece with three advertisements:

```xml
<div type='other' mode="vertical-rl">
  <div type='advert'>
    <!-- first contents -->
  </div>
  <div type='advert'>
    <!-- second contents -->
  </div>
  <div type='advert'>
    <!-- third contents -->
  </div>
</div>
```

means that all three advertisements are written from right to left in vertical layout (the default).

Compared to this:
```xml
<div type='other' mode="vertical-rl">
  <div type='advert'>
    <!-- first contents -->
  </div>
  <div type='advert' mode="horizontal-tb" dir='ltr'>
    <!-- second contents -->
  </div>
  <div type='advert'>
    <!-- third contents -->
  </div>
</div>
```

here advertisements 1 and 3 are in the default direction as in the first example, while number 2 is horizontal left-to-right. The upshot is that you should try to find the most top level `div` to encode mode and direction once, instead of specifying it on every single div as in the last example, which is equivalent to the one above:
```xml
<div>
  <div type='advert' mode="vertical-rl" dir='rtl'>
    <!-- first contents -->
  </div>
  <div type='advert' mode="horizontal-tb" dir='ltr'>
    <!-- second contents -->
  </div>
  <div type='advert' mode="vertical-rl" dir='rtl'>
    <!-- third contents -->
  </div>
</div>
```

### Example

The following example encodes the header of [this issue](https://kjc-sv034.kjc.uni-heidelberg.de/ecpo/publications.php?magid=1&isid=22&ispage=1) to showcase the most important elements and attributes in action:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-model href="https://raw.githubusercontent.com/exc-asia-and-europe/ecpo/master/ecpo.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?>
<!DOCTYPE ecpo [
    <!ENTITY gaiji "&#xe111;">
]>
<fold xml:id="jb_3798_1939-04-24_0001+0004">
    <!-- … start recto page   -->
    <div type="page" page="recto" n="1">
        <div type="head" dir="rtl" mode="horizontal-tb">
            <div>
                晶報<lb/>
            </div>
            <div dir="ltr" mode="horizontal-tb">
                The Crystal<lb/>
                發行人 A. L. Teodoro<lb/>
            </div>
            <div>
                館址漢口路二九九號　電話九三四二八<lb/>
                中華郵政特准掛號立券按照總包優益寄送之報紙<lb/>
                ◀公共租界工部局登記證Ｃ字廿四號▶<lb/> 
                ◀第三千七百九十六號▶<lb/>
                中華民國貳拾捌年四月廿二日　星期六　今日兩全張售國幣貳分四厘　本報創刊於民國八年三月三日<lb/>
            </div>
            <!--  …  -->
        </div>
        <!--  …  -->
    </div>    
</fold>

```
### Remindings

* The advertisements in the middle or any parts that do not belong to any page (neither verso nor recto) still need to be independently "div"-ed apart. Or the grammatical error would come out. 
```xml
..................
<fold xml:id="jb_3798_1939-04-24_0001+0004">
    <!-- … start recto page   -->
    <div type="page" page="recto" n="1">
    .................
    </div> 
    <div type="page" page="verso" n="4">
    .................
    </div>
    <!-- besides the two pages above there would be still some parts below to div  -->
    <div>
    .................
    </div>      
</fold>

```
* Don't forget the line break at the end of each line.

### Page structure

The project has made some decisions about the recording sequence of pages. basically, we follow the normal reading sequence, so on a "page 1 and 4" fold, page 1 comes first, and on a "page 2 and 3" fold, page 2 comes first. In addition, we decided to record the contents of the "middle of the fold" always after the contents of the verso page. 

Examples:
"page 1 and 4" fold and "page 5 and 8" fold:

``` 
Pages 1 and 5:
[masthead] or [header top]
[advertisement right, advertisement left]
page contents
outer margin
<pb/>
```

```
<fold xml:id="jb_3798_1939-04-24_0001+0004">
    <!-- … start recto page   -->
    <div type="page" page="recto" n="1">
        <div type="head" dir="rtl" mode="horizontal-tb">
        	<!--  …  -->
        </div>
        <div type="advert"><!--  …  --></div>
        <div type="article"><!--  …  --></div>
        <div type="margin">
        	<!--  …  --><pb/>
        </div>
    </div>  
    <!-- start verso page   -->
    <!--  …  -->
</fold>
```

``` 
Pages 4 and 8: 
[header top]
page contents
outer margin
<pb/>
central fold
```

```
<fold xml:id="jb_3798_1939-04-24_0001+0004">
    <!-- … start recto page   -->
	    <!--  …  -->
    <!-- start verso page   -->
    <div type="page" page="verso" n="4">
        <div type="margin" dir="rtl" mode="horizontal-tb">
        	<!--  …  -->
        </div>
        <div type="article"><!--  …  --></div>
        <div type="advert"><!--  …  --></div>
        <div type="margin">
        	<!--  …  --><pb/>
        </div>
    </div>  
	<!-- start middle of the fold -->
    <div type="margin" dir="rtl" mode="vertical-rl">
        <div type="advert">
			<!--  …  -->
		</div>
    </div>  
</fold>
```


"page 2 and 3" fold and "page 6 and 7" fold:

``` 
Pages 2 and 6:
[header top]
page contents
outer margin
<pb/>
central fold
```

```
<fold xml:id="jb_3795_1939-04-21_0002+0003">
    <!-- start verso page   -->
    <div type="page" page="verso" n="2">
        <div type="margin" dir="rtl" mode="horizontal-tb">
        	<!--  …  -->
        </div>
        <div type="article"><!--  …  --></div>
        <div type="advert"><!--  …  --></div>
        <div type="margin">
        	<!--  …  --><pb/>
        </div>
    </div>  
	<!-- start middle of the fold -->
    <div type="margin" dir="rtl" mode="vertical-rl">
        <div type="advert">
			<!--  …  -->
		</div>
    </div>  
    <!-- … start recto page   -->
	    <!--  …  -->
</fold>
```


``` 
Pages 3 and 7: 
[header top]
page contents
outer margin
<pb/>
```

```
<fold xml:id="jb_3795_1939-04-21_0002+0003">
    <!-- start verso page   -->
    	<!--  …  -->
    <!-- … start recto page   -->
    <div type="page" page="recto" n="3">
        <div type="head" dir="rtl" mode="horizontal-tb">
        	<!--  …  -->
        </div>
        <div type="advert"><!--  …  --></div>
        <div type="article"><!--  …  --></div>
        <div type="margin">
        	<!--  …  --><pb/>
        </div>
    </div>  
</fold>
```
