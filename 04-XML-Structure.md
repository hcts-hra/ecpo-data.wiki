### Validation

We use a minimal markup schema, to create consistent representations of the texts. 
The schema is located inside our repository.

The schema is also used by travis to validate your files. If you wish to run the tests on your own computers before pushing changes to GitHub you need to consult the documentation for your editor of choice. There is likely going to be a button, or alternatively validation happens continuously during input. 

### Basic Structure

Our schema uses X elements:
-   `<fold>`
-   `<div>` \(division\)
-   `<p>`  \(paragraph\) 
-   `<lb/>` \(line break\)
-   `<pb/>` \(page break\)

#### Fold
All files must have a `<fold>` root element, with an `@xml:id` attribute with the source images file name as id. There can not be any text contents directly in the `<fold>`. On each fold please encode recto-verso pairs in their correct sequence see the [wikipedia entry](https://en.wikipedia.org/wiki/Recto_and_verso) for a full explanation:
![vertical-rl recto-verso](https://upload.wikimedia.org/wikipedia/commons/thumb/f/fa/Recto_and_verso_RTL.svg/1200px-Recto_and_verso_RTL.svg.png)

#### Division
We have four types of divisions which must be specified as `@type` attribute. You can nest divisions freely. But one division per segment should be the norm. 
-   article
-   image
-   advert
-   other
-   head (for running head on top of page)
-   margin (for margin)

#### Paragraphs and Lines
Line-breaks need to be encoded, whenever they occur in the document. 
We do not mark individual lines, sentences, etc, but paragraphs. A paragraph must appear inside a `<div>` and you should use your own judgment where these begin or end. We want to capture the semantics of the contents, not the visual appearance of the layout. 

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
        <div type="head">
            <div dir="rtl" mode="horizontal-tb">
                晶報<lb/>
            </div>
            <div dir="ltr" mode="horizontal-tb">
                The Crystal<lb/>
                發行人 A. L. Teodoro<lb/>
            </div>
            <div dir="rtl" mode="horizontal-tb">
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