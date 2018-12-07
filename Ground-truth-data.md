The collected ground-truth data covers both the role and structural analysis. Their form is designed for human readability. Moreover, they are independent of the presence of critical cells in tables.

Each ground-truth (in the folder `data/gt`) table is accompanied with two recordsets: `ENTRIES` and `LABELS`. The first of them specifies entries. Each record presents an entry as a triple `<value, provenance, set of associated labels>`. For example, a fragment of `ENTRIES` recordset is shown below

|`ENTRY`|`PROVENANCE`|`LABELS`                      |
|-------|------------|------------------------------|
|`243`  |`T11`       |`"2002 [B11]", "balance [T4]"`|
|`2871` |`S11`       |`"2002 [B11]", "imports [S4]"`|

In `LABELS` recordset each record presents a label as a triple `<value, provenance, parent reference`> as demonstrated below

|`LABEL`  |`PROVENANCE`|`PARENT`              |
|---------|------------|----------------------|
|`balance`|`T4`        |`other ict goods [R3]`|
|`imports`|`S4`        |`other ict goods [R3]`|

## Experiment description

We put all of Troy_200 tables with style features into the single spreadsheet file (`data/TangoDataset.xlsx`). Each of 200 tables is located in a separate sheet. The pair of tags `$START` and `$END` points out to its location inside the sheet. We initially used this file in our previous experiment described in the paper ([Shigarov et al., 2016](#references)).

We implemented two rulesets, first of them in CRL format (`result/crl2j/rules.dslr` or `result/drools-dsl/rules.dslr`) and second one in CLP format (`result/jess/rules.clp`). [See the description of the ruleset](#ruleset).

We transformed automatically all tables of the single spreadsheet into the relational form, using `TabbyXL2, version 1.0.1` (downloadable from [GitHub](https://github.com/cellsrg/tabbyxl2/releases/tag/v1.0.1)) with three different options: 
* The first option (`CRL2J`) is to use the CRL-to-Java translation. We automatically generate Java source code from CRL rules with our CRL interpreter and compile it to Java byte code, and then run this generated program with JRE. See the folder `results/crl2j`.
* The second option (`DROOLS-DSL`) uses the [`Drools Expert`](https://www.drools.org) rule engine. We automatically map CRL rules to DRL ones with the DSL specification, and the executing them with `Drools Expert` rule engine. See the folder `results/drools-dsl`.
* The third option (`JESS`) is based on the [`JESS`](http://www.jessrules.com) rule engine. We develop a ruleset in CLP (CLIPS) format in corresponding to our CRL ruleset, and then execute the `CLP` ruleset with `JESS` rule engine. See the folder `results/jess`.

The folder `results/crl2j/extracted` | `results/drools-dsl/extracted` | `results/jess/extracted` contains the relational tables extracted automatically by `CRL2J` | `DROOLS-DSL` | `JESS` option respectively. Similarly to the ground-truth data, each extracted table (in folder `results/../extracted`) is accompanied with two recordsets: `ENTRIES` and `LABELS`. This provides the matching the results against the ground-truth data to evaluate the performance automatically.

We also stored the log files with the results of the program running of `TabbyXL2` (`results/../results.log`).

We evaluated the performance of `TabbyXL2` for all options, using standard metrics: `recall`, `precision`, and `F-measure`. We adapted them as follows. When R is a set of instances in the result table and S is a set of instances in the corresponding source table, then: `recall` = R&cap;S/S and `precision` = R&cap;S/R. An instance refers to an entry, label, entry-label pair, or label-label pair. These metrics were separately calculated for each type of instances (entries, labels, entry-label pairs, and label-label pairs). 

The results of the performance evaluation of all options are stored into the log files (`results/../eval.log`).

The performance evaluation confirms the applicability of the implemented rulesets to process a bunch of different arbitrary tables of the same genre (government statistical websites). The experiment demonstrates that `TabbyXL2` can be used for developing programs for the transformation of spreadsheet data into the relational form.
