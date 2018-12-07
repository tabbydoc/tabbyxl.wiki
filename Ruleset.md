We used this ruleset to transform the tables of the dataset into the relational form. It consists of 16 following rules:
* `Rule-1` replaces each cell value matching `\#` or `s` on `0`.
* `Rule-2` replaces each cell value such as `F`, `x`, `NA`, horizontal ellipsis, or dash on `null`. 
* `Rule-3` replaces dashes or hyphens at the beginning of a negative number on the regular minus symbol.
* `Rule-4` generates labels from non-empty cells of the topmost row. 
* `Rule-5` searches for head rows top down beginning from the topmost one, examining pairs of neighbor rows. It expects that column labels in the pair form a hierarchy. If a non-empty cell `c` located on `i`-row in the top-right region spans several columns and non-empty cells `c1,...,cn` are located in these nested columns on `i+1`-row, then the cell `c` contains a parent label for labels produced from the cells `c1,...,cn`.
* `Rule-6` creates labels from non-empty cells in the leftmost column. 
* `Rule-7` continues to generate labels from cells located below the head in case when their values are not numbers.
* `Rule-8` generates entries from numeric values of the remaining cells located below the head.
* `Rule-9` we use to fix indentation. It sets up the indent for each cell when its string value begins from a hyphen-minus character. The next two rules recover a hierarchy of row labels located in the leftmost column. 
* `Rule-10` searches for parent-child pairs among row labels assuming that each new level of a hierarchy appends one additional indent (two spaces) in cells of nested labels.
* `Rule-11` associates a child label with parent one when the parent cell with a boldface text is located above the child cell with a regular text. Exceptions are made for third cases where a parent candidate is `Total`, `All`, or `I alt`. They are ignored.
* The three rules: `Rule-12`, `Rule-13` and `Rule-14`, place labels into synthetic categories: `ColCat`, `RowCat1,...,RowCatN`.
* `Rule-15` associates an entry with a terminal label when they are originated from cells located in the same column.
* `Rule-16` connects an entry and all labels when their cells are in the same row.

The ruleset was implemented in two formats CRL (`result/crl2j/rules.dslr` or `result/drools-dsl/rules.dslr`) and CLP (`result/jess/rules.clp`).