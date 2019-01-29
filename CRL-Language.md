CRL is a domain-specific language designed to express table analysis and interpretation rules (see [CRL rules](crl-rules)).
Its grammar in Extended Backus-Naur form is demonstrated below.
```
rule         = 'rule' <a Java integer literal> 'when' condition 'then' action 'end' <EOL> {rule} <EOF>
condition    = query identifier [':' constraint {',' constraint} [',' assignment {',' assignment}]] <EOL> {condition}
constraint   = <a Java boolean expr>
assignment   = identifier ':' <a valid Java expr>
query        = 'cell' | 'entry' | 'label' | 'category' | 'no cells' | 'no entries' | 'no labels' | 'no categories' 
action       = merge | split | set text | set indent | set mark | new entry | new label | add label | set parent | set category | group <EOL> {action}
merge        = 'merge' identifier 'with' identifier
split        = 'split' identifier
set text     = 'set text' <a Java string expr> 'to' identifier
set indent   = 'set indent' <a Java integer expr> 'to' identifier
set mark     = 'set mark' <a Java string expr> 'to' identifier
new entry    = 'new entry' identifier ['as' <a Java string expr>]
new label    = 'new label' identifier ['as' <a Java string expr>]
add label    = 'add label' identifier | (<a Java string expr> 'of' identifier | <a Java string expr>) 'to' identifier
set parent   = 'set parent' identifier 'to' identifier
set category = 'set category' identifier | <a Java string expr> 'to' identifier
group        = 'group' identifier 'with' identifier
identifier   = <a Java identifier>
```

* [ANTLR Grammar of CRL](../blob/master/src/main/resources/crl_gram.g)
* [DSL specification of CRL-dialect for Drools](https://github.com/tabbydoc/tabbyxl/blob/master/src/main/resources/crl2.dsl)
***

# Syntax diagrams
### crl: 
> import_stmt* crl_rule+
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/crl_diagram.svg" alt="CRL diagram"/></p>

### import_stmt:
> 'import' import_item ';' EOL
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/import_stmt_diagram.svg" alt="Import_statement diagram" /></p>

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
> ( set_mark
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

### set_mark: 
> 'set mark' java_expression 'to' Identifier
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/set_mark_diagram.svg" alt="Set_mark diagram"/></p>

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

### print: 
> ( 'print' | 'printf' ) <java_expression>
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/c_print_diagram.svg" alt="Print diagram"/></p>

### Identifier: 
> ( '$' | '_' | LETTER )( '$' | '_' | LETTER | DIGIT )+
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/Identifier_diagram.svg" alt="Identifier diagram"/></p>

### advanced_identifier: 
> Identifier ( '.' query index? )?
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/advanced_identifier_diagram.svg" alt="Advanced_identifier diagram"/></p>

### index: 
> '[' Int_literal ']'
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/index_diagram.svg" alt="Index diagram"/></p>

### Int_literal: 
> DIGIT+
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/int_literal_diagram.svg" alt="Int_literal diagram"/></p>

### DIGIT: 
> [0-9]
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/DIGIT_diagram.svg" alt="DIGIT diagram"/></p>

### LETTER: 
> [A-Za-z]
<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/LETTER_diagram.svg" alt="LETTER diagram"/></p>
