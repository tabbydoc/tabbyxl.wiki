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
> crl ::= importing* rule*
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/crl.svg" alt="crl ::= importing* rule*"/></p>

### importing
> 'import static' java_identifier ('.' java_identifier)* '.*'? ';'? EOL
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagrams/importing.svg" alt="importing ::= 'import static' java_identifier ('.' java_identifier)* '.*'? ';'? EOL" /></p>

### crl_rule:
> 'rule #' Int_literal EOL 'when' EOL condition+ 'then' EOL action+ 'end' EOL?
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_rule_diagram.svg" alt="CRL_rule diagram"/></p>

### condition:
> for_all | not_exists
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/condition_diagram.svg" alt="Condition diagram"/></p>

### for_all
> query Identifier ( ':' constraint ( ',' constraint )* ( ',' assignment )* )? EOL
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/for_all_diagram.svg" alt="For_all diagram"/></p>

### not_exists: 
> 'no' query ( ':' constraint ( ',' constraint )* )? EOL
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/not_exists_diagram.svg" alt="Not_exists diagram"/></p>

### query: 
> 'cell'
           | 'entry'
           | 'label'
           | 'category'
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/query_diagram.svg" alt="Query diagram"/></p>

### constraint: 
> <java_boolean_expression>
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/constraint_diagram.svg" alt="Constraint diagram"/></p>

### assignment: 
> Identifier ':' <java_expression>
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/assignment_diagram.svg" alt="Assignment diagram"/></p>

### action: 
> ( set_tag
           | set_text
           | set_indent
           | set_value
           | split
           | merge
           | new_label
           | add_label
           | set_category
           | set_parent
           | new_entry
           | group
           | c_print
           | update ) EOL
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/action_diagram.svg" alt="Action diagram"/></p>

### set_tag: 
> 'set tag' java_expression 'to' Identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/set_tag_diagram.svg" alt="Set_tag diagram"/></p>

### set_text: 
> 'set text' java_expression 'to' Identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/set_text_diagram.svg" alt="Set_text diagram"/></p>

### set_indent: 
> 'set indent' Int_literal 'to' Identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/set_indent_diagram.svg" alt="Set_indent diagram"/></p>

### split: 
> 'split' Identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/split_diagram.svg" alt="Split diagram"/></p>

### merge: 
> 'merge' Identifier 'with' Identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/merge_diagram.svg" alt="Merge diagram"/></p>

### new_entry: 
> 'new entry' Identifier ( 'as' java_expression )?
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/new_entry_diagram.svg" alt="New_entry diagram"/></p>

### set_value: 
> 'set value' java_expression 'to' advanced_identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/set_value_diagram.svg" alt="Set_value diagram"/></p>

### set_category: 
> 'set category' java_expression 'to' advanced_identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/set_category_diagram.svg" alt="Set_category diagram"/></p>

### set_parent: 
> 'set parent' advanced_identifier 'to' advanced_identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/set_parent_diagram.svg" alt="Set_parent diagram"/></p>

### group: 
> 'group' advanced_identifier 'with' advanced_identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/group_diagram.svg" alt="Group diagram"/></p>

### add_label: 
> 'add label' java_expression ( 'of' java_expression )? 'to' advanced_identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/add_label_diagram.svg" alt="Add_label diagram"/></p>

### new_label: 
> 'new label' Identifier ( 'as' java_expression )?
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/new_label_diagram.svg" alt="New_label diagram"/></p>

### update: 
> 'update' advanced_identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/update_diagram.svg" alt="Update diagram"/></p>

## Resources
* [ANTLR Grammar of CRL](../blob/master/src/main/resources/CRL.g)
* [DSL specification of CRL-dialect for Drools](../blob/master/src/main/resources/crl.dsl)
