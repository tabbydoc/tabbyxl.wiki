CRL is our domain-specific language (DSL) designed to express simple rules for table analysis and interpretation.

# Contents
* [EBNF](#ebnf)
* [Ruleset](#ruleset)
    * [Import](#import)
    * [Rule](#rule)
* [Condition](#condition)
    * [Query type](#query-type)
    * [Assignment](#assignment)
* [Action](#action)
    * [Cell cleansing](#cell-cleansing)
        * [Cell merging](#cell-merging)
        * [Cell splitting](#cell-splitting)
        * [Cell content modification](#cell-content-modification)
    * [Role analysis](#role-analysis)
        * [Cell annotating](#cell-annotating)
        * [Entry and label generating](#entry-and-label-generating)
    * [Structural analysis](#structural-analysis)
        * [Entry-label associating](#entry-label-associating)
        * [Label-label associating](#label-label-associating)
    * [Interpretation](#interpretation)
        * [Label categorizing](#label-categorizing)
        * [Label grouping](#label-grouping)
* [Implementation](#implementation)

# EBNF

CRL's simplified grammar in the Extended Backus-Naur form (W3C's notation) is demonstrated below:

```
ruleset      ::= import* rule*
import       ::= 'import static' identifier ('.*')? EOL
rule         ::= 'rule #' id EOL 'when' EOL condition* 'then' EOL action* 'end' EOL?
condition    ::= query_type identifier? (':' (constraint (',' constraint)* (',' assignment)? | assignment))? EOL
query_type   ::= 'cell' | 'entry' | 'label' | 'category' | 
                 'no cells' | 'no entries' | 'no labels' | 'no categories'
assignment   ::= identifier ':' expression
action       ::= merge | split | set_text | set_indent | 
                 set_tag | new_entry | new_label | 
                 add_label | set_parent | set_category | group
merge        ::= 'merge' identifier 'with' identifier EOL
split        ::= 'split' identifier EOL
set_text     ::= 'set text' expression 'to' identifier EOL
set_indent   ::= 'set indent' expression 'to' identifier EOL
set_tag      ::= 'set tag' expression 'to' identifier EOL
new_entry    ::= 'new entry' identifier ('as' expression)? EOL
new_label    ::= 'new label' identifier ('as' expression)? EOL
add_label    ::= 'add label' (identifier | expression ('of' (identifier | expression))?) 'to' identifier EOL
set_parent   ::= 'set parent' identifier 'to' identifier EOL
set_category ::= 'set category' (identifier | expression) 'to' identifier EOL
group        ::= 'group' identifier 'with' identifier EOL
```

where
* `identifier` is a Java simple name (a single identifier) or Java qualified name (a sequence of identifiers separated by '.'),
* `id` is a Java integer literal,
* `constraint` is a Java Boolean expression,
* `expression` is a Java expression.

# Ruleset

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/ruleset.svg" alt="Railroad diagram"/></p>

```
ruleset ::= import* rule*
```

_Ruleset_ can contain imports and rules. 

## Import

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/import.svg" alt="Railroad diagram" /></p>

```
import ::= 'import static' identifier ('.*')? EOL
```

_Import_ is just Java static import statement. If necessary Java static methods and constants should be imported to be accessible in rules.

## Rule

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/rule.svg" alt="Railroad diagram"/></p>

```
rule ::= 'rule #' id EOL 'when' EOL condition* 'then' EOL action* 'end' EOL?
```

_Rule_ typically maps explicit features (layout, style, and text of cells) of an arbitrary table into its implicit semantic data items (entries, labels, and categories). Each rule is expressed as a production in the form presented below

```
rule #id
  when 
    condition1
    condition2
    ...
  then
    action1
    action2
    ...
end
```

The attribute `id` is an integer number that determines the order of executing this rule. 
The left-hand side (`when`) of a rule consists of one or more [_conditions_](#condition).
The right-hand side (`then`) that contains [_actions_](#action).
When all conditions placed in the left-hand side of a rule are true then the right-hand side of the rule is executed.

# Condition

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/condition.svg" alt="Railroad diagram"/></p>

```
condition  ::= query_type identifier? (':' (constraint (',' constraint)* (',' assignment)? | assignment))? EOL
```

_Condition_ enables querying available facts (cells, entries, labels, and categories) of a table.
There are two kinds of conditions: `EXIST` and `NOT EXIST`. 
A condition of the first kind (`EXIST`) requires that there exists at least one fact of a specified type which satisfies a set of constraints as shown below:

```
cell variable: constraints, assignments
entry variable: constraints, assignments
label variable: constraints, assignments
category variable: constraints, assignments
```

A condition of the first kind consists of three parts. In its order of occurrence, the first is a keyword that denotes a [_type of queried facts_](#query-type). The second is `variable`, a variable of the specified type. 
The third optional part begins with the colon character. 
It specifies constraints (Java boolean expressions separated by ',') for restricting the requested facts.
The comma character separating the constraints is the logical conjunction of them. 
It also optionally defines an [_assignment_](#Assignment) for binding an additional variable with a value.
A condition without constraints allows querying all facts of a specified type. 

A condition of the second kind (`NOT EXIST`) determines that there exist no facts of a specified type, which satisfy a set of constraints:

```
no cells: constraints
no entries: constraints
no labels: constraints
no categories: constraints
```

The first part of these conditions is a keyword for satisfying a type of fact. The second part contains constraints on the facts.

## Query type

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/query_type.svg" alt="Railroad diagram"/></p>

```
query_type ::= 'cell' | 'entry' | 'label' | 'category' | 
               'no cells' | 'no entries' | 'no labels' | 'no categories'
```

All queried facts in one condition belong to one of the following types of the [Table Object Model](table-object-model): 
* `cell` ([`CCell`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/CCell.java)), 
* `entry` ([`CEntry`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/CEntry.java)), 
* `label` ([`CLabel`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/CLabel.java)), 
* `category` ([`CCategory`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/CCategory.java)). 

## Assignment 

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/assignment.svg" alt="Railroad diagram"/></p>

```
assignment ::= identifier ':' expression
```

_Assignment_ (`variable: value`) sets a value (Java expression) to a variable.

# Action

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/action.svg" alt="Railroad diagram"/></p>

```
action ::= merge | split | set_text | set_indent | 
           set_tag | new_entry | new_label |
           add_label | set_parent | set_category | group
```

_Action_ modifies the existed facts or creates new ones about the table. 
They can be divided into four groups by their functions: _cell cleansing_, _role analysis_, _structural analysis_, and _interpretation_.

## Cell cleansing
Hand-coded tables often have an inaccurate layout (e.g. improperly split or merged cells) and messy text content (e.g. typos, homoglyphs, extra spaces, or errors in indents).
The several actions are addressed to the issues of cell cleansing that can be used as the preprocessing stage.

### Cell merging

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/merge.svg" alt="Railroad diagram"/></p>

```
merge ::= 'merge' identifier 'with' identifier EOL
```

Two cells can be merged when they share one border.
The action combines two adjacent cells `cell1` and `cell2` into the one merged cell: 

```
merge cell1 with cell2
```

As a result, the addressee `cell2` becomes a merged cell with new coordinates that span both cells. 

### Cell splitting
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/split.svg" alt="Railroad diagram"/></p>

```
split ::= 'split' identifier EOL
```

This action allows dividing a merged cell `cell` that spans _n_-tiles into _n_-cells.

```
split cell
```

Each of the _n_-cells completely copies content and style from the merged cell and coordinates from the corresponding tile. 

Cell splitting is mostly needed to divide merged cells that contain entries. 
Since an entry can be associated with only one label in each category, when a cell consists of _n_-tiles and contains _m_-entries, then usually it should be considered as a container for _n_ x _m_ repeating entries. 
In these cases, cell splitting allows avoiding the complexity of associating entries from merged cells with labels from one category.

#### Example 1

The table shown in the picture below (_a_) contains the merged cells (`1`, `4`, and `5`).

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/sample_clean1.svg" alt="Sample Table" width="500px" width="500px"/></p>

We can split them, using the following rule:

```
rule #n
  when
    cell cc: cl == 1, rt == 1, blank
    cell c: cl > cc.cr, rt > cc.rb
  then
    split c
end
```

As a result, the table (_a_) is transformed into the table (_b_).

### Cell content modification

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/set_text.svg" alt="Railroad diagram"/></p>

```
set_text ::= 'set text' expression 'to' identifier EOL
```

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/set_indent.svg" alt="Railroad diagram"/></p>

```
set_indent ::= 'set indent' expression 'to' identifier EOL
```

There are two actions modifying cell content.
The first sets a new value `string_value` to a cell `cell`:

```
set text string_value to cell
```

Some string processing (e.g. regular expressions and string matching algorithms) implemented as Java-methods can be involved in the action. 

The second one modifies the indent value `integer_value` of a cell `cell`:

```
set indent integer_value to cell
```

## Role analysis

The actions of this group aims to recover entries and labels as functional data items presented in tables. 
They also enable associating cells with user-defined tags that can assist in both role and structural analysis.

### Cell annotating

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/set_tag.svg" alt="Railroad diagram"/></p>

```
set_tag ::= 'set tag' expression 'to' identifier EOL
```

The action provides annotating a cell `cell` with a tag word or phrase `string_value`:

```
set tag string_value to cell
```

The assigned tag can substitute the corresponding constraints in subsequent rules. It allows using more laconic conditions in subsequent rules. The typical practice is to set a tag to all cells, which play the same role or are located in the same table functional region. Thereafter, such tags can be used in subsequent rules instead of repeating constraints on cell location in the regions.

#### Example 2

Looking at the pivot tables shown in the picture below, 
we can assume that each of them has an empty cell (stub head region) located in the top-left corner.
It can be considered as a _critical cell_ (Nagy, 2012) which determines three functional regions: body, head, and stub.

The rule based on the assumption adds the tag word (`body`) to each cell `c` located in the body.

```
rule #n1
  when
    cell cc: cl == 1, rt == 1, blank
    cell c: cl > cc.cr, rt > cc.rb
  then
    set tag "body" to c
end
```

Similarly, we can write rules for tagging the corresponding cells with the words: `head` and `stub`.

```
rule #n2
  when
    cell cc: cl == 1, rt == 1, blank
    cell c: cl > cc.cr, rb <= cc.rb
  then
    set tag "head" to c
end

rule #n3
  when
    cell cc: cl == 1, rt == 1, blank
    cell c: cr <= cc.cr, rt > cc.rb
  then
    set tag "stub" to c
end
```

As a result of matching these rules against the cells of the table shown in the picture below, 

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/sample_annot1.svg" alt="Sample Table" width="500px" width="500px"/></p>

we recover the following facts:

```
 c1=(cl=3, rt=3, cr=3, rb=3, value="1", tag="body"),...,
c12=(cl=6, rt=5, cr=6, rb=5, value="5", tag="body"),
c13=(cl=3, rt=1, cr=4, rb=1, value="a", tag="head"),...,
c18=(cl=6, rt=2, cr=6, rb=2, value="d", tag="head"),
c19=(cl=1, rt=3, cr=1, rb=4, value="e", tag="stub"),...,
c23=(cl=2, rt=5, cr=2, rb=5, value="g", tag="stub")
```

### Entry and label generating

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/new_entry.svg" alt="Railroad diagram"/></p>

```
new_entry ::= 'new entry' identifier ('as' expression)? EOL
```

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/new_label.svg" alt="Railroad diagram"/></p>

```
new_label ::= 'new label' identifier ('as' expression)? EOL
```

Two actions presented below generate entries and labels in a cell `cell`, 
using string expressions `entry_value` and `label_value` usually obtained as a result of string processing its textual content:

```
new entry cell as entry_value
new label cell as label_value
```

The following short form creates an entry and a label from the cell text:

```
new entry cell
new label cell
```

#### Example 3 
The bilingual table that is shown in the picture below duplicates labels in two languages (Greek and Latin symbols).

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/sample_role1.svg" alt="Sample Table" width="250px"/></p>

Assuming that the first label (word) in a cell is written in one language and the second in other, we can use the rule below
to generate two labels from each cell located in the leftmost column or the topmost row:

```
rule #n
  when
    cell c: cl==1 || rt==1, !blank
  then
    new label c as token(c, 0)
    new label c as token(c, 1)
end
```

In this example, we expect that the function `token` is implemented as a Java-method and imported into the rules.
It returns a token (word) specified by an index from the text of a cell.

For the table this rule generates 8 labels:

```
l1=(value="α"), l2=(value="a"),..., l7=(value="𝛿"), l8=(value="d")
```

#### Example 4

For tables similar to the one shown in the picture below, 

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/sample_role2.svg" alt="Sample Table" width="250px"/></p>

where any cell under the topmost row contains a text as `key=value`, 
the following rule creates a label from the key-part and an entry from the value-part of the text:

```
rule #n
  when
    cell c: rt > 1
  then
    new label c as left(c, '=')
    new entry c as right(c, '=')
end
```

The functions `left` and `right` are implemented as Java-methods.
In the presented case, they extract substrings before and after the character (`=`) respectively.

For the table this rule generates 9 entries and 9 labels:

```
e1=(value="1"),..., e9=(value="9"), 
l1=(value="a"),..., l9=(value="i")
```

## Structural analysis

The actions of this group recovers pairs of two kinds: entry-label and label-label.

### Entry-label associating

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/add_label.svg" alt="Railroad diagram"/></p>

```
add_label ::= 'add label' (identifier | expression ('of' (identifier | expression))?) 'to' identifier EOL
```

The action binds an entry `entry` with a label `label`: 

```
add label label to entry
```

There are two additional ways to create an entry-label pair.
The first associates an entry `entry` with a label specified by its value (`label_value`) from a category indicated by its name (`category_name`):

```
add label label_value of category_name to entry
```

The second creates a pair between them similarly but using a defined category `category`:

```
add label label_value of category to entry
```

In both cases, an attempt to find the label in the specified category is made firstly.
When the label could not be found it is created and associated with the specified category.

#### Example 5

The table shown in the picture below depicts the use of a cell background color ([`Color.GRAY`](https://docs.oracle.com/javase/7/docs/api/java/awt/Color.html) in the cell `B2`) as a reference to the footnote (`e`).

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/sample_struct1.svg" alt="Sample Table" width="250px"/></p>

We can recover this relationship, using the style features as follows:

```
rule #n
  when
    entry e: cell.style.bgColor == Color.GRAY
  then
    add label "e" of "footnotes" to e
end
```

We assume that the following facts exist before executing the rule:

```
c1=(style.bgColor=Color.GRAY, entries={e1}),
e1=(value="1", cell=c1)
```

As a result, we generate the new facts after its execution:

```
e1=(value="1", cell=c1, labels={l1}), l1=(value="e", category=d1),
d1=(name="footnotes", labels={l1})
```

### Label-label associating

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/set_parent.svg" alt="Railroad diagram"/></p>

```
set_parent ::= 'set parent' identifier 'to' identifier EOL
```

This action connects two labels `label1` as a parent and `label2` as its child:

```
set parent label1 to label2
```

#### Example 6
A header located in the stub (leftmost column) often begins with an indent presented as a series of spaces, dots, or other padding characters. 
Usually, the indents denote hierarchical label-label pairs.
For example, when each level in a label hierarchy augments the indents with two additional dots as shown in the picture below,

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/sample_struct2.svg" alt="Sample Table" width="250px"/></p>
 
we can recover label-label pairs as follows: 

```
rule #n
  when
    cell c1: cl == 1
    cell c2: cl == 1, rt > c1.rt, indent == c1.indent + 2
    no cells: cl == 1, rt > c1.rt, rt < c2.rt, indent == c1.indent
  then
    set parent c1.label to c2.label
end
```

As a result, we recover the following label-label pairs:

```
(c,c1), (c1,c11), (c1,c12), (c,c2), (c2,c21), (d,d1), (d1,d11) 
```

## Interpretation

The actions of this group includes actions for recovering label-category pairs.

### Label categorizing
 
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/set_category.svg" alt="Railroad diagram"/></p>

```
set_category ::= 'set category' (identifier | expression) 'to' identifier EOL
```

The action of label categorizing consists in associating a label `label` with a category `category`:

```
set category category to label
```

Furthermore, a string expression `category_name` presenting the name of a category can also be used as an argument:

```
set category category_name to label
```

In the latter case, an attempt to find or create the category with this name is made.

#### Example 7
Some tables contain category names among their headings.
The stub head of the table shown in the picture below contains two category names: `A` is for the category of the column labels (`a1`, `a2`, and `a3`) and `B` is for the category of the row labels (`b1` and `b2`).

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/sample_interpret1.svg" alt="Sample Table" width="250px"/></p>

The names can be used to create corresponding categories and to categorize labels.
In the case of tables similar to this one, 
we can assume that a cell in the top-left corner (stub head) contains two category names:
the first one describes column labels and the second one addresses row labels.

The rule below creates a category from the first token (word) contained in the top-left corner cell and uses it to categorize column labels:

```
rule #n
  when
    cell cc: cl == 1, rt == 1
    label l: cell.rt == 1
  then
    set category token(cc, 0) to l
end
```

In the case of the shown table, we generate the following facts:

```
l1=(value="a1", category=d1), l2=(value="a2", category=d1), 
l3=(value="a3", category=d1), d1=(name="A", labels={l1, l2, l3})
```

### Label grouping

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/group.svg" alt="Railroad diagram"/></p>

```
group ::= 'group' identifier 'with' identifier EOL
```

Arbitrary tables often place all labels of one category in the same row or column.
Consequently, it can be supposed that the labels belong to a category without defining its name.
In the cases, grouping two or more labels means that they all belong to an undefined category.
The action places two labels `label1` and `label2` in one group:

```
group label1 with label2
```

All labels of a group can be associated with only one category. 

#### Example 8

The stub of the pivot table shown in the picture below consists of two columns.

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/sample_interpret2.svg" alt="Sample Table" width="250px"/></p>

We can suppose that all stub labels originated from one column belong to the same undefined category.
The rule below arranges its stub labels (see also [Example 2](#example-2)) into two groups (`{h, i}` and `{j, k, l}`):

```
rule #n
  when
    label l1: cell.tag == "stub"
    label l2: cell.tag == "stub", cell.rt == l1.cell.rt
  then
    group l1 with l2
end
```

## Implementation
* [CRL's grammar in ANTLR3 format](../blob/master/src/main/resources/CRL.g)
* [DSL specification of CRL-dialect for Drools](../blob/master/src/main/resources/crl.dsl)
