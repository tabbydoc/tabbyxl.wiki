CRL is a domain-specific language designed to express table analysis and interpretation rules (see [CRL rules](crl-rules)). Its simplified grammar in Extended Backus-Naur form (W3C's notation) and Railroad diagrams are demonstrated below.

## EBNF
```
crl          ::= importing* rule*
importing    ::= 'import static' java_identifier ('.' java_identifier)* '.*'? ';'? EOL
rule         ::= 'rule #' java_integer_literal EOL 'when' EOL condition* 'then' EOL action* 'end' EOL?
condition    ::= 'no'? query java_identifier? (':' (constraint (',' constraint)* (',' assignment)? | assignment))? EOL
query        ::= 'cell' | 'cells' | 'label' | 'labels' | 'entry' | 'entries' | 'category' | 'categories'
constraint   ::= java_boolean_expression
assignment   ::= java_identifier ':' java_string_expression
action       ::= merge | split | set_text | set_indent | set_tag | new_entry | new_label | add_label | set_parent | set_category | group
merge        ::= 'merge' operand 'with' operand EOL
split        ::= 'split' operand EOL
set_text     ::= 'set text' operand 'to' operand EOL
set_indent   ::= 'set indent' operand 'to' operand EOL
set_tag      ::= 'set tag' operand 'to' operand EOL
new_entry    ::= 'new entry' operand ('as' operand)? EOL
new_label    ::= 'new label' operand ('as' operand)? EOL
add_label    ::= 'add label' operand ('of' operand)? 'to' operand EOL
set_parent   ::= 'set parent' operand 'to' operand EOL
set_category ::= 'set category' operand 'to' operand EOL
group        ::= 'group' operand 'with' operand EOL
operand      ::= java_expression
```

## Railroad diagrams
### crl
> importing* rule*
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/crl.svg" alt="crl diagram"/></p>

### importing
> 'import static' java_identifier ('.' java_identifier)* '.*'? ';'? EOL
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/importing.svg" alt="importing diagram" /></p>

### rule
> 'rule #' java_integer_literal EOL 'when' EOL condition* 'then' EOL action* 'end' EOL?
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/rule.svg" alt="rule diagram"/></p>

### condition
> 'no'? query java_identifier? (':' (constraint (',' constraint)* (',' assignment)? | assignment))? EOL
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/condition.svg" alt="condition diagram"/></p>

### query
> 'cell' | 'cells' | 'label' | 'labels' | 'entry' | 'entries' | 'category' | 'categories'
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/query.svg" alt="query diagram"/></p>

### constraint
> java_boolean_expression
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/constraint.svg" alt="constraint diagram"/></p>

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
