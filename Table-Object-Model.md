The model is designed for representing both a physical structure and logical data items of an arbitrary table in the process of its analysis and interpretation. The picture below demonstrates the data items of the model (cells, entries, labels, and categories)

The model is implemented by the package [`ru.icc.td.tabbyxl.model`](../tree/master/src/main/java/ru/icc/td/tabbyxl/model).
The classes of the package correspond to naming conventions of `JavaBeans` specification.
Data items of the model (cells, entries, labels, and categories) are objects of these classes. 
They can be asserted as facts into the working memory of any rule engine that is compatible with `JSR-94` specification.

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/table_concepts.png" alt="Table Concepts" width="500"/></p>

The model includes two interrelated layers: _physical_ represented by the collection of cells 
and _logical_ that consists of three collections of _entries_ (values), _labels_ (keys), and _categories_ (concepts).
It deliberately resorts to the two-way references between the layers to provide convenient access to their objects in table analysis and interpretation rules. The picture below depicts the relationships between the model data items.

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/table_object_model.png" alt="Table object model" width="350"/></p>

## Physical Layer

[`CCell`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/CCell.java) class represents common cell features that can be presented in tagged documents of well-known formats, such as Excel, Word, or HTML.

`CCell` object represents a cell with the following features:

* _Location_: _cl_ — left column, _rt_ — top row, _cr_ — right column, and _rb_ — bottom row. A cell can be located on several consecutive rows and columns, covering a few grid tiles, which always compose a rectangle. Moreover, two cells cannot overlap each other. 
* _Style_ ([`CStyle`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/style/CStyle.java)): _font_ ([`CFont`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/style/CFont.java)) — font features (_name_, _color_, _height_, etc.), _bgColor_ and _fgColor_ --- background and foreground colors, _rotation_ — text rotation, _horzAlignment_ ([`HorzAlignment`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/style/HorzAlignment.java)) and _vertAlignment_ ([`VertAlignment`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/style/VertAlignment.java)) — horizontal and vertical alignment, _leftBorder_, _topBorder_, _rightBorder_, and _bottomBorder_ ([`CBorder`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/style/CBorder.java)) — border features (types, colors, ect.).
* _Content_: _text_ — textual content, _indent_, and _type_ ([`CellType`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/CellType.java)) — its literal data type (_NUMERIC_, _DATE_, _STRING_, etc.).
* _Annotation_: _mark_ — a user-defined word or phrase to annotate the cell.
* _Logical layer references_: _entries_ (a set of entries) and _labels_ (a set of labels) originated from this cell. One cell can contain several entries and labels at the same time. 

For example, an initial state of some cells (`c1`,...,`c6`) shown in the picture above can be represented as follows:

```
c1=(cl=1,rt=1,cr=1,rb=2,text=null)
c2=(cl=2,rt=1,cr=3,rb=1,text="Retail Sales")
c3=(cl=2,rt=2,cr=2,rb=2,text="FY2016 (thousands of dollars)")
c4=(cl=1,rt=3,cr=1,rb=3,style.font.bold=true,text="Electronics")
c5=(cl=1,rt=4,cr=1,rb=4,text="- Phones")
c6=(cl=2,rt=4,cr=2,rb=4,text="11.2",type=NUMERIC)
```

## Logical Layer

[`CEntry`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/CEntry.java) object serves to represent a data value of a table. It consists of the following attributes: `value` — a value (text), 
`labels` — a set of labels associated with this entry, and `cell` — the physical layer reference to a cell as its origin that serves as data provenance. 
An entry can be associated with only one label in each category.

[`CLabel`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/CLabel.java) represents a label (key) that addresses one or more entries (data values). It is defined as follows: `value` — a value (text), 
`children` — a set of labels which are children of this label, 
`parent` — its parent label, `category` — an associated category, `cell` — the physical layer reference to a cell as its origin (data provenance). 

[`CCategory`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/CCategory.java) models a category of labels as follows: `name` — an internal name, 
`URI` — a uniform resource identifier representing this category (concept) in an external vocabulary, `labels` — a set of its labels.
Each label is associated with only one category. Labels combined into a category can be organized as one or more trees.

This layer allows representing items differently depending on table transformation goals.
For example, one of the possible goals can generate the entry (`e1`), labels (`l1`,...,`l5`), and categories (`d1`,...,`d4`) from the table shown in the picture above as follows:

```
e1=(value="11200", labels={l1,l2,l3,l5}, cell=c6)
l1=(value="retail", category=d1, cell=c2)
l2=(value="2016", category=d2, cell=c3)
l3=(value="u.s. dollars", category=d3, cell=c3)
l4=(value="electronics", children={l5,...}, category=d4, cell=c4)
l5=(value="phones", parent=l4, category=d4, cell=c5)
d1=(name="SALE CHANNEL", labels={l1,...})
d2=(name="FISCAL YEAR", labels={l2,...})
d3=(name="CURRENCY", labels={l3,...})
d4=(name="PRODUCT", labels={l4,l5,...})
```