CRL rules are designed for table analysis and interpretation. 
They map explicit features (layout, style, and text of cells) of an arbitrary table into its implicit semantic data items (entries, labels, and categories).

Each rule is expressed as a production in the form presented below
```
rule #i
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

A number that follows the keyword `rule` determines the order of executing this rule. 
The left hand side (`when`) of a rule consists of one or more _conditions_ that enable to query available facts which are cells, entries, labels, and categories of a table.
Each of the conditions listed in the left hand side of a rule has to be true to execute its right hand side (`then`) that contains _actions_ to modify the existed or to generate new facts about the table.

# Conditions

We use two kinds of conditions. 
The first requires that there exists at least one fact of a specified data type, which satisfies a set of constraints:
```
cell variable: constraints, assignments
entry variable: constraints, assignments
label variable: constraints, assignments
category variable: constraints, assignments
```

The condition consists of three parts. In its order of occurrence, the first is a keyword which denotes one of the following fact types: `cell`, `entry`, `label`, or `category`. 
The second is `variable`, a variable of the specified fact type. 
The third optional part begins with the colon character. 
It defines constraints for restricting the requested facts and assignments for binding additional variables with values.
A _constraint_ is a boolean expression in Java.
The comma character separating the constraints is the logical conjunction of them. 
An _assignment_ (`variable: value`) sets a value (Java expression) to a variable.
A condition without constraints allows querying all facts of specified type. 

The second kind of conditions determines that there exist no facts of a specified type, which satisfy a set of constraints:
```
no cells: constraints
no entries: constraints
no labels: constraints
no categories: constraints
```
The firt part of these conditions is a keyword for satisfying a type of facts. The second part contains constraints on the facts.

# Actions

## Cell cleansing

### Cell merging

Two cells can be merged when they share one border.
The action combines two adjacent cells `$cell1` and `$cell2` into the one merged cell: 
```
merge $cell1 with $cell2
```
As a result, the addressee `$cell2` becomes a merged cell with new coordinates that span both cells. 

### Cell splitting
This action allows dividing a merged cell `$cell` that spans _n_-tiles into _n_-cells.
```
split $cell
```
Each of the _n_-cells completely copies content and style from the merged cell and coordinates from the corresponding tile. 

Cell splitting is mostly needed to divide merged cells that contain entries. 
Since an entry can be associated with only one label in each category, when a cell consists of _n_ tiles and contains _m_ entries, then usually it should be considered as a container for _n_ x _m_ repeating entries. 
In these cases, cell splitting allows avoiding the complexity of associating entries from merged cells with labels from one category.

#### Example 1.
The table shown in the picture below (_a_) contains the merged cells (`1`, `4`, and `5`).
We can split them, using the following rule:
```
rule #1
  when
    cell $cc: cl == 1, rt == 1, blank
    cell $c: cl > $cc.cr, rt > $cc.rb
  then
    split $c
end
```
As a result, the table (_a_) is transformed into the table (_b_).

### Cell content modification

There are two actions modifying cell content.
The first sets a new value `string_value` to a cell `$cell`:
```
set text string_value to $cell
```
Some string processing (e.g. regular expressions and string matching algorithms) implemented as Java-methods can be involved in the action. 

The second one modifies the indent value `integer_value` of a cell `$cell`:
```
set indent integer_value to $cell
```

## Role analysis

## Structural analysis

## Interpretation
