# Concepts

* A cell is characterized by the position (coordinates) in the column and row space, style, and content.
* A cell can be located on several consecutive rows and columns, covering several grid tiles which always form a rectangle.
* A cell can contain only text not images.
* One cell can contain several data items simultaneously.

***

Moreover, the class of processed tables is also restricted by the following general assumptions about relationships of cells.
\begin{itemize}
\item A cell can serve as either entry or label. 
The terms ``entry'' and ``label'' correspond to the meaning that was suggested in the paper \citep{Wang1996}.
An entry represents a data value and a label describes (addresses) entries. 
\item A label can address entries and other labels either in rows or columns only 
thus labels can form hierarchical relationships among themselves. 
\item A label can be a value of a dimension.
\end{itemize}

***
<img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/table_concepts.png" alt="Table Concepts" width="500"/>

***

# Model

The model is designed for representing both a physical structure and logical data items of an arbitrary table in the process of its analysis and interpretation.
It includes two interrelated layers: _physical_ represented by the collection of cells 
and _logical_ that consists of three collections of _entries_ (values), _labels_ (keys), and _categories_ (concepts).
We deliberately resort to the two-way references between the layers to provide convenient access to their objects in table analysis and interpretation rules.

***
<img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/table_object_model.png" alt="Table object model" width="350"/>

***

## Physical Layer

[`CCell`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/CCell.java) class represents common cell features that can be presented in tagged documents of well-known formats, such as Excel, Word, or HTML.
`CCell` object is a cell with the following attributes:

* _Location_: `cl` --- left column, `rt` --- top row, `cr` --- right column, and `rb` --- bottom row. A cell located on several consecutive rows and columns covers a few grid tiles, which always compose a rectangle. Moreover, two cells cannot overlap each other. 
* _Style_: `font` --- font features (`name`, `color`, `height`, etc.), `bgColor` and `fgColor` --- background and foreground colors, `rotation` --- text rotation, `horzAlignment` and `vertAlignment` --- horizontal and vertical alignment, `leftBorder`, `topBorder`, `rightBorder`, and `bottomBorder` --- border features (types, colors), and `style` encapsulates the listed attributes.
* _Content_: `text` --- textual content, `indent` --- indent, and `type` --- its literal data type (`NUMERIC`, `DATE`, `STRING`, etc.).
* _Annotation_: `mark` --- a user-defined word or phrase to annotate the cell.
* _Logical layer references_: `entries` (a set of entries) and `labels` (a set of labels) originated from this cell. Thus, a cell can contain several entries and labels. 

For example, an initial state of some cells (`c1`,...,`c6`) shown in Fig. 1 can be represented as follows:

```
c1=(cl=1,rt=1,cr=1,rb=2,text=null)
c2=(cl=2,rt=1,cr=3,rb=1,text="Retail Sales")
c3=(cl=2,rt=2,cr=2,rb=2,text="FY2016 (thousands of dollars)")
c4=(cl=1,rt=3,cr=1,rb=3,style.font.bold=true,text="Electronics")
c5=(cl=1,rt=4,cr=1,rb=4,text="- Phones")
c6=(cl=2,rt=4,cr=2,rb=4,text="11.2",type=NUMERIC)
```

## Logical Layer

`Entry` object serves to represent a data value of a table. It consists of the following attributes: `value` --- a value (text), 
`labels` --- a set of labels associated with this entry, and `cell` --- the physical layer reference to a cell as its origin that serves as data provenance. 
An entry can be associated with only one label in each category.

`Label` represents a label (key) that addresses one or more entries (data values). It is defined as follows: `value` --- a value (text), 
`children` --- a set of labels which are children of this label, 
`parent` --- its parent label, `category` --- an associated category, `cell` --- the physical layer reference to a cell as its origin (data provenance). 

`Category` models a category of labels as follows: `name` --- an internal name, 
`uri` --- a uniform resource identifier representing this category (concept) in an external vocabulary, `labels` --- a set of its labels.
Each label is associated with only one category. Labels combined into a category can be organized as one or more trees.

This layer allows representing items differently depending on target requirements of the table transformation.
For example, one of the possible target can generate the entry (`e1`), labels (`l1`,...,`l5`), and categories (`d1`,...,`d4`) 
for the table shown in Fig. 1 as follows:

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

They can be presented as a tuple of a target relational table (Fig.).

The model is implemented by the package [`ru.icc.td.tabbyxl.model`](../tree/master/src/main/java/ru/icc/td/tabbyxl/model).
The classes of the package correspond to naming conventions of `JavaBeans` specification.
Data items of the model (cells, entries, labels, and categories) are objects of these classes. 
They can be asserted as facts into the working memory of any rule engine that is compatible with `JSR-94` specification.