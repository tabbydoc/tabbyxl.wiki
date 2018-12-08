The table analysis and interpretation rules are intended to map explicit features (layout, style, and text of cells) of an arbitrary table into its implicit semantic data items (entries, labels, and categories).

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

## Role analysis

## Structural analysis

## Interpretation
