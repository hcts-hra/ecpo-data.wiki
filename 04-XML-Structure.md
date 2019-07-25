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

#### Fold
All files must have a `<fold>` root element, with an `@xml:id` attribute with the source images file name as id. There can not be any text contents directly in the `<fold>`

#### Division
We have four types of divisions which must be specified as `@type` attribute. You can nest divisions freely. But one division per segment should be the norm. 
-   article
-   image
-   advert
-   other

#### Paragraphs and Lines
Line-breaks need to be encoded, whenever they occur in the document. 
We do not mark individual lines, sentences, etc, but paragraphs. A paragraph must appear inside a `<div>` and you should use your own judgment where these begin or end. We want to capture the semantics of the contents, not the visual appearance of the layout. 

### Example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<fold xml:id="jb_3797_1939-04-23">
    <div type="other">
        <p>
            報晶<lb/>
            The Crystal<lb/>
            發行人 A. L. Teodoro<lb/>
            八二四三九話電 號九九二路口漢址館<lb/>
            紙報之送寄益優包總照按券立號掛准特政郵華中<lb/>
            ◀號四廿字Ｃ證記登局部工界租共公▶<lb/>
            ◀號六十九百七千三第▶<lb/>
            日三月三年八國民於刊創報本 厘四分貳幣國售張全兩日今 六期星 日二廿月四年捌拾貳國民華中<lb/>
        </p>
    </div>
</fold>
```