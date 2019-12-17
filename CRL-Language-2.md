CRL is our domain-specific language (DSL) designed to express simple rules for table analysis and interpretation.

## EBNF
CRL's simplified grammar in the Extended Backus-Naur form (W3C's notation) is demonstrated below.
```
ruleset      ::= import* rule*
import       ::= 'import static' identifier ('.' identifier)* ('.*')? EOL
rule         ::= 'rule #' int_literal EOL 'when' EOL condition* 'then' EOL action* 'end' EOL?
condition    ::= query_type identifier? (':' (constraint (',' constraint)* (',' assignment)? | assignment))? EOL
query_type   ::= 'cell' | 'entry' | 'label' | 'category' | 'no cells' | 'no entries' | 'no labels' | 'no categories'
assignment   ::= identifier ':' expression
action       ::= merge | split | set_text | set_indent | set_tag | new_entry | new_label | add_label | set_parent | set_category | group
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
group        ::= 'group' identifier 'with' identifier
```

where
* `identifier` is a Java simple name (a single identifier) or Java qualified name (a sequence of identifiers separated by '.')
* `int_literal` is a Java integer literal
* `constraint` is a Java Boolean expression
* `expression` is a Java expression

## Ruleset

> ruleset ::= import* rule*
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/ruleset.svg" alt="Railroad diagram"/></p>

The ruleset can contain imports and rules. 

### Import

> import ::= 'import static' identifier ('.' identifier)* '.*'? ';'? EOL
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/import.svg" alt="Railroad diagram" /></p>

The import is just Java static import statement. If necessary Java static methods and constants should be imported to be accessible in rules.

### Rule

> rule ::= 'rule #' number EOL 'when' EOL condition* 'then' EOL action* 'end' EOL?
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/rule.svg" alt="Railroad diagram"/></p>

The rule maps explicit features (layout, style, and text of cells) of an arbitrary table into its implicit semantic data items (entries, labels, and categories). Each rule is expressed as a production in the form presented below
```
rule #number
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

`#number`, a number that follows the keyword `rule`, determines the order of executing this rule. 
The left-hand side (`when`) of a rule consists of one or more [_conditions_](#conditions) that enable to query available facts which are cells, entries, labels, and categories of a table.
Each of the conditions listed in the left-hand side of a rule has to be true to execute its right-hand side (`then`) that contains [_actions_](#actions) to modify the existed or to generate new facts about the table.

### Condition
> condition ::= query_type identifier? (':' (constraint (',' constraint)* (',' assignment)? | assignment))? EOL
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/condition.svg" alt="Railroad diagram"/></p>

> query_type ::= 'cell' | 'entry' | 'label' | 'category' | 'no cells' | 'no entries' | 'no labels' | 'no categories'
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/query_type.svg" alt="Railroad diagram"/></p>

### constraint
> java_boolean_expression
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/constraint.svg" alt="constraint diagram"/></p>

> assignment   ::= identifier ':' java_string_expression
> java_identifier ':' java_string_expression
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/assignment.svg" alt="Railroad diagram"/></p>

We use two kinds of conditions. 
The first requires that there exists at least one fact of a specified data type, which satisfies a set of constraints:
```
cell variable: constraints, assignments
entry variable: constraints, assignments
label variable: constraints, assignments
category variable: constraints, assignments
```

The condition consists of three parts. In its order of occurrence, the first is a keyword which denotes one of the following fact types: `cell` ([`CCell`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/CCell.java)), `entry` ([`CEntry`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/CEntry.java)), `label` ([`CLabel`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/CLabel.java)), or `category` ([`CCategory`](../blob/master/src/main/java/ru/icc/td/tabbyxl/model/CCategory.java)) (see the [table object model](table-object-model)). 
The second is `variable`, a variable of the specified fact type. 
The third optional part begins with the colon character. 
It defines constraints for restricting the requested facts and assignments for binding additional variables with values.
A _constraint_ is a Java boolean expression.
The comma character separating the constraints is the logical conjunction of them. 
An _assignment_ (`variable: value`) sets a value (Java expression) to a variable.
A condition without constraints allows querying all facts of a specified type. 

The second kind of conditions determines that there exist no facts of a specified type, which satisfy a set of constraints:
```
no cells: constraints
no entries: constraints
no labels: constraints
no categories: constraints
```
The first part of these conditions is a keyword for satisfying a type of facts. The second part contains constraints on the facts.

### assignment
> java_identifier ':' java_string_expression
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/assignment.svg" alt="assignment diagram"/></p>

### action
> merge | split | set_text | set_indent | set_tag | new_entry | new_label | add_label | set_parent | set_category | group
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/action.svg" alt="action diagram"/></p>

### merge
> 'merge' Identifier 'with' Identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/merge.svg" alt="merge diagram"/></p>

### split
> 'split' Identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/split.svg" alt="split diagram"/></p>

### set_text
> 'set text' java_expression 'to' Identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/set_text.svg" alt="set_text diagram"/></p>

### set_indent
> 'set indent' Int_literal 'to' Identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/set_indent.svg" alt="set_indent diagram"/></p>

### set_tag
> 'set tag' java_expression 'to' Identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/set_tag.svg" alt="set_tag diagram"/></p>

### new_entry
> 'new entry' Identifier ( 'as' java_expression )?
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/new_entry.svg" alt="new_entry diagram"/></p>

### new_label
> 'new label' Identifier ( 'as' java_expression )?
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/new_label.svg" alt="new_label diagram"/></p>

### add_label
> 'add label' java_expression ( 'of' java_expression )? 'to' advanced_identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/add_label.svg" alt="add_label diagram"/></p>

### set_parent
> 'set parent' advanced_identifier 'to' advanced_identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/set_parent.svg" alt="set_parent diagram"/></p>

### set_category
> 'set category' java_expression 'to' advanced_identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/set_category.svg" alt="set_category diagram"/></p>

### group
> 'group' advanced_identifier 'with' advanced_identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/group.svg" alt="group diagram"/></p>

### operand
> java_expression
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/operand.svg" alt="operand diagram"/></p>

## Resources
* [ANTLR Grammar of CRL](../blob/master/src/main/resources/CRL.g)
* [DSL specification of CRL-dialect for Drools](../blob/master/src/main/resources/crl.dsl)
