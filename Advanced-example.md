This example demonstrates an experiment on transforming 200 arbitrary tables of the existing dataset into the relational form.

# Contents
* [Data description]()
    * [Files]()
    * [Ground-truth data]()
* [Experiment description]()
* [Ruleset Implementations](ruleset-implementations)
    * [Pure CRL (CRL2J)](#pure-crl-(crl2j))
    * [CRL-dialect as DSL of Drools (Drools-DSL)]()
    * [DRL (Drools)]()
    * [CLP (JESS)]()
* [Steps to reproduce]()
    * [With CRL2J](#with-crl2j)
    * [With Drools-DSL](#with-drools-dsl)
    * [With Drools](#with-drools)
    * [With JESS](#with-jess)
* [Performance evaluation]()
* [References]()

# Data description

This dataset is designed to evaluate `TabbyXL2, version 1.0.1`, a tool for the rule-based transformation of spreadsheet data from arbitrary to relational tables, that is freely available at [GitHub](https://github.com/cellsrg/tabbyxl2/releases/tag/v1.0.1). Our source data are based on the existing dataset of tables called `Troy_200` ([Nagy, 2016](#references)) that contains 200 arbitrary tables as CSV files collected from 10 different government statistical websites. They were collected for the experiment on data extraction from tables that is presented in the paper ([Embley et al., 2016](#references)). We use its earlier version that stores the original tables with style features (fonts, alignment, and indentation) as Excel spreadsheets (available at the [link](http://tango.byu.edu/data)).

The dataset contains the following material:
* all of `Troy_200` tables with style features put into a single spreadsheet file;
* the ground-truth data we prepared for the automatic performance evaluation of TabbyXL2 in the role and structural stages of the table analysis;
* CRL and CLP rulesets designed for transforming `Troy_200` arbitrary tables into the relational form;
* the log files with the results of the program running and with the results of the performance evaluation of `TabbyXL2`.

The dataset provides all required data to reproduce the experiment including the program running and automatic performance evaluation of `TabbyXL2`, using three following options:
* `CRL2J` option: `TabbyXL2` automatically generates Java source code from CRL rules with our CRL interpreter and compile it to Java byte code, and then runs this generated program with JRE.
* `DROOLS-DSL` option: `TabbyXL2` automatically maps CRL rules to DRL ones with the DSL specification, and runs the executing them with [Drools Expert](https://www.drools.org) rule engine.
* `JESS` option: `TabbyXL2` runs the executing CLP ruleset corresponding to our CRL ruleset with [JESS](http://www.jessrules.com) rule engine.

## Files

The experiment dataset includes the following files

|Directory/File              | Description                                                             |
|----------------------------|-------------------------------------------------------------------------|
|`data/gt`                   | 200 ground-truth tables for automatic performance evaluation            |
|`data/TangoDataset.xlsx`    | 200 arbitrary tables in the single workbook (as a source)               |
|`result/crl2j`              | `CRL2J` option results                                                  |
|`results/crl2j/extracted`   | 200 relational tables automatically extracted from the source           |
|`results/crl2j/eval.log`    | Log file with results of the performance evaluation                     |
|`results/crl2j/results.log` | Log file with results of the program running                            |
|`result/crl2j/rules.dslr`   | CRL ruleset                                                             |
|`result/drools-dsl`         | `DROOLS-DSL` option results                                             |
|`result/drools-dsl/config/crl2.dsl`| DSL specification for CRL-to-DRL mapping                         |
|`result/drools-dsl/config/drools-dsl.properties`| Configuration file for using `Drools Expert` rule engine|
|`results/drools-dsl/extracted`   | 200 relational tables automatically extracted from the source      |
|`results/drools-dsl/eval.log`    | Log file with results of the performance evaluation                |
|`results/drools-dsl/results.log` | Log file with results of the program running                       |
|`result/drools-dsl/rules.dslr`   | CRL ruleset                                                        |
|`result/jess`              | `JESS` option results                                                    |
|`result/jess/config/jess.properties`| Configuration file for using `JESS` rule engine                 |
|`results/jess/extracted`   | 200 relational tables automatically extracted from the source            |
|`results/jess/eval.log`    | Log file with results of the performance evaluation                      |
|`results/jess/results.log` | Log file with results of the program running                             |
|`result/jess/rules.clp`    | CLP (CLIPS) ruleset                                                      |
|`README.md`                | this file                                                                |

## Ground-truth data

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

# Experiment description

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

## Ruleset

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

# Ruleset Implementations
## Pure CRL (CRL2J)
```
import ru.icc.td.tabbyxl.model.*
import ru.icc.td.tabbyxl.model.style.*

rule #1
  when
    cell $c : rt > 1, cl > 1, !blank, text.matches( "#|s" )
  then
    set text "0" to $c
    update $c
end

rule #2
  when
    cell $c : rt > 1, cl > 1, !blank, text.matches( "F|\\.|\\.{2}+|\\.{3}+|\\u2026|\\u2014|x|-|NA" )
  then
    set text null to $c
    update $c
end

rule #3
  when
    cell $c : rt > 1, cl > 1, !blank, text.matches( "(\\u2012|\\u2013|\\u2014|\\u2015|\\u002D|\\u2212|\\uFF0D)(\\d+(\\s|\\.|,)?\\d*)+(E|%|\\*)?" ), $t :text
  then
    set text "-".concat($t.substring(1)) to $c
    update $c
end

rule #4
  when
    cell $c : rt == 1, cl > 1, !blank
  then
    set mark "ColumnHeading" to $c
    new label $c
    update $c
end

rule #5
  when
    cell $c1 : mark == "ColumnHeading"
    cell $c2 : mark == null, rt > 1, cl > 1, !blank, rt == $c1.rb + 1, ( $c1.cl <= cl && cr < $c1.cr ) || ( $c1.cl < cl  && cr <= $c1.cr )
  then
    set mark "ColumnHeading" to $c2
    new label $c2
    set parent $c1.label to $c2.label
    update $c1
    update $c2
end

rule #6
  when
    cell $c : rt > 1, cl == 1, !blank, mark == null
  then
    set mark "RowHeading" to $c
    new label $c
    update $c
end

rule #7
  when
    cell $c0 : rt == 1, cl == 1, !blank
    cell $c1 : rt > 1, cl > 1, !blank, mark == null, !text.matches( "(-|\\+|\\$)?(\\d+(\\s|\\.|,)?\\d*)+(E|%|\\*)?" )
    cell $c2 : rt > 1, cl > 1, !blank, mark == null, cl <= $c1.cl
  then
    set mark "RowHeading" to $c2
    new label $c2
    update $c2
end

rule #8
  when
    cell $c : cl > 1, rt > 1, !blank, mark == null
  then
    set mark "DataCell" to $c
    new entry $c
    update $c
end

rule #9
  when
    cell $c : cl == 1, mark == "RowHeading", (int)text.charAt(0) == 45, $t : text
  then
    set indent 2 to $c
    update $c
end

rule #10
  when
    cell $c1 : cl == 1, mark == "RowHeading"
    cell $c2 : cl == 1, mark == "RowHeading", rt > $c1.rt, indent == $c1.indent + 2
    no cells : cl == 1, mark == "RowHeading", indent == $c1.indent, rt > $c1.rt, rt < $c2.rt
  then
    set parent $c1.label to $c2.label
end

rule #11
  when
    cell $c1 : cl == 1, mark == "RowHeading", style.font.bold, indent == 0, !text.matches( "(?i)(Total\\s*)|(I alt\\s*)|(All\\s*)" )
    cell $c2 : cl == 1, mark == "RowHeading", rt > $c1.rt, style.font.normal, indent == 0
    no cells : cl == 1, mark == "RowHeading", style.font.bold, rt > $c1.rt, rt < $c2.rt, indent == 0
  then
    set parent $c1.label to $c2.label
end

rule #12
  when
    cell $c : mark == "ColumnHeading"
  then
    set category "ColumnHeading" to $c.label
end

rule #13
  when
    cell $c1 : rt == 1, cl > 1, !blank, $index: cl
    cell $c2 : mark == "RowHeading", cl == $c1.cl
  then
    set category "RowHeading" + $index to $c2.label
end

rule #14
  when
    cell $c1 : rt == 1, cl == 1
    cell $c2 : mark == "RowHeading", cl == 1
  then
    set category "RowHeading1" to $c2.label
end

rule #15
  when
    cell $c1 : mark == "ColumnHeading", label.terminal
    cell $c2 : mark == "DataCell", cl == $c1.cl
  then
    add label $c1.label to $c2.entry
end

rule #16
  when
    cell $c1 : mark == "RowHeading"
    cell $c2 : mark == "DataCell", rt == $c1.rt
  then
    add label $c1.label to $c2.entry
end
```

# Steps to reproduce

Download and install [Java SE Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.

*Note that `TabbyXL2` uses Java compiler included in JDK to compile Java code automatically generated from CRL rules with `CRL2J` option. This requires to use JDK, not JRE. However, JRE is enough for reproducing this experiment with `DROOLS-DSL` or `JESS` option. In that case, you can use [Java SE Runtime Environment 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.*

Download and unpack zip archive that contains the experiment data files into your directory.
Download and unpack [`TabbyXL2v1.0.1.zip`](https://github.com/cellsrg/tabbyxl2/releases/tag/v1.0.1) into this directory.

*Note that you can also build TabbyXL2.jar, the required executable JAR with dependencies, from [the source code](https://github.com/cellsrg/tabbyxl2/tree/v1.0.1).*

As a result you will get the following structure of your directory:
```
+-- data/
¦   +-- TangoDataset.xlsx
¦   L-- gt/
+-- results/
¦   +-- crl2j/
¦   ¦   +-- extracted/
¦   ¦   +-- eval.log
¦   ¦   +-- results.log
¦   ¦   L-- rules.dsrl
¦   +-- drools-dsl/
¦   ¦   +-- config/
¦   ¦   ¦   +-- crl2.dsl
¦   ¦   ¦   L-- drools-dsl.properties
¦   ¦   +-- extracted/
¦   ¦   +-- eval.log
¦   ¦   +-- results.log
¦   ¦   L-- rules.dsrl
¦   L-- jess/
¦       +-- config/
¦       ¦   +-- lib/
¦       ¦   ¦   L-- [jess.jar]
¦       ¦   L-- jess.properties
¦       +-- extracted/
¦       +-- eval.log
¦       +-- results.log
¦       L-- rules.clp
+-- README.md
L-- TabbyXL2.jar
```

Change to your directory that contains the unpacked data and `TabbyXL2`
```bash
cd <path to your directory>
```
Run `TabbyXL2` in your console as explained below.

## With CRL2J

In order to obtain results, run the executable JAR with the following command:
```bash
java -jar TabbyXL.jar -input data/TangoDataset.xlsx -ruleset results/crl2j/rules.dslr -ignoreSuperscript true -useCellText false -debuggingMode false -output results/crl2j/extracted -useShortNames true
```

*Note that, with this option, you should run `java` included in JDK, not JRE. Otherwise, you get the following message:*
```
java.lang.IllegalStateException
        at ru.icc.td.tabbyxl.crl2j.compiler.CharSequenceCompiler.<init>(CharSequenceCompiler.java:28)
        at ru.icc.td.tabbyxl.crl2j.RuleCodeGen.compileAllRules(RuleCodeGen.java:23)
        at ru.icc.td.tabbyxl.TabbyXL.loadEngine(TabbyXL.java:738)
        at ru.icc.td.tabbyxl.TabbyXL.fireWithOurEngine(TabbyXL.java:748)
        at ru.icc.td.tabbyxl.TabbyXL.main(TabbyXL.java:499)
```
*If you see this message, then, please, check that you run `java` included in JDK (try to use `"%JAVA_HOME%/bin/java"` instead of `java`).*

See the extracted data in the output directory `results/crl2j/extracted`.

In order to evaluate the obtained results, run the executable JAR with the following command:
```bash
java -cp TabbyXL.jar ru.icc.td.tabbyxl.evaluation.Evaluator results/crl2j/extracted data/gt
```

See the results of the performance evaluation in the console output.

## With Drools-DSL

In order to obtain results, run the executable JAR with the following command:
```bash
java -jar TabbyXL.jar -input data/TangoDataset.xlsx -ruleset results/drools-dsl/rules.dslr -ignoreSuperscript true -useCellText false -debuggingMode false -output results/drools-dsl/extracted -useShortNames true -ruleEngineConfig results/drools-dsl/config/drools-dsl.properties
```

See the extracted data in the output directory `results/drools-dsl/extracted`.

*Note that the configuration file `results/drools-dsl/config/drools-dsl.properties` contains the reference to the DSL-specification `results/drools-dsl/config/crl2.dsl` in `DSL` attribute as shown below:*
```
RULE_SERVICE_PROVIDER = http://drools.org/
RULE_SERVICE_PROVIDER_IMPL = org.drools.jsr94.rules.RuleServiceProviderImpl
SOURCE = dslr
DSL = results/drools-dsl/config/crl2.dsl
```
*If you change the current directory for running the program then you should also put the correct reference to the DSL-specification in `DSL` attribute.*

See the extracted data in the output directory `results/drools-dsl/extracted`.

In order to evaluate the obtained results, run the executable JAR with the following command:
```bash
java -cp TabbyXL.jar ru.icc.td.tabbyxl.evaluation.Evaluator results/drools-dsl/extracted data/gt
```

See the results of the performance evaluation in the console output.

## With Drools

## With JESS

Install [JESS](http://www.jessrules.com) firstly. Download it from [the official site](http://www.jessrules.com/jess/download.shtml). Unpack the library file `jess.jar` from the downloaded archive (`Jess71p2.zip`) and place it into the directory `results/jess/config/lib`.

In order to obtain results, run the executable JAR with the following command on Windows:
```bash
java -cp results/jess/config/lib/jess.jar;TabbyXL.jar ru.icc.td.tabbyxl.TabbyXL -input data/TangoDataset.xlsx -ruleset results/jess/rules.clp -ignoreSuperscript true -useCellText false -debuggingMode false -output results/jess/extracted -useShortNames true -ruleEngineConfig results/jess/config/jess.properties
```
Or run the executable JAR with the following command on Linux:
```bash
java -cp results/jess/config/lib/jess.jar:TabbyXL.jar ru.icc.td.tabbyxl.TabbyXL -input data/TangoDataset.xlsx -ruleset results/jess/rules.clp -ignoreSuperscript true -useCellText false -debuggingMode false -output results/jess/extracted -useShortNames true -ruleEngineConfig results/jess/config/jess.properties
```

See the extracted data in the output directory `results/jess/extracted`.

In order to evaluate the obtained results, run the executable JAR with the following command:
```bash
java -cp TabbyXL.jar ru.icc.td.tabbyxl.evaluation.Evaluator results/jess/extracted data/gt
```

See the results of the performance evaluation in the console output.

# Performance evaluation

As a result of the performance evaluation, using any option (`CRL2J`, `DROOLS-DSL`, or `JESS`), you will see the following results at the end of the output:

SUMMARY OF RESULTS:

|           |`entries`                 |`labels`               |`entry-label pairs`      |`label-label pairs`|
|-----------|--------------------------|-----------------------|-------------------------|-------------------------|
|`recall`   |`0.9813217 (16602/16918)` |`0.9965013 (4842/4859)`|`0.9772999 (34270/35066)`|`0.93888354 (1951/2078)`
|`precision`|`0.99957854 (16602/16609)`|`0.9363759 (4842/5171)`|`0.9965396 (34270/34389)`|`0.9784353 (1951/1994)`

SUMMARY OF ERRORS:

```
Tables processed with errors, total = 25
False negatives, total = 1256 in 25 tables
False positives, total = 498 in 14 tables

List of tables processed with errors:
	1	C10006.xlsx	(false negatives, total = 3;	false positives, total = 0)
	2	C10025.xlsx	(false negatives, total = 50;	false positives, total = 46)
	3	C10034.xlsx	(false negatives, total = 15;	false positives, total = 13)
	4	C10035.xlsx	(false negatives, total = 6;	false positives, total = 0)
	5	C10036.xlsx	(false negatives, total = 3;	false positives, total = 0)
	6	C10038.xlsx	(false negatives, total = 1;	false positives, total = 1)
	7	C10047.xlsx	(false negatives, total = 12;	false positives, total = 14)
	8	C10052.xlsx	(false negatives, total = 6;	false positives, total = 0)
	9	C10053.xlsx	(false negatives, total = 4;	false positives, total = 0)
	10	C10071.xlsx	(false negatives, total = 1;	false positives, total = 0)
	11	C10079.xlsx	(false negatives, total = 7;	false positives, total = 8)
	12	C10082.xlsx	(false negatives, total = 948;	false positives, total = 316)
	13	C10083.xlsx	(false negatives, total = 3;	false positives, total = 0)
	14	C10091.xlsx	(false negatives, total = 5;	false positives, total = 0)
	15	C10094.xlsx	(false negatives, total = 3;	false positives, total = 0)
	16	C10111.xlsx	(false negatives, total = 10;	false positives, total = 3)
	17	C10117.xlsx	(false negatives, total = 4;	false positives, total = 2)
	18	C10120.xlsx	(false negatives, total = 87;	false positives, total = 34)
	19	C10121.xlsx	(false negatives, total = 8;	false positives, total = 0)
	20	C10132.xlsx	(false negatives, total = 18;	false positives, total = 18)
	21	C10133.xlsx	(false negatives, total = 26;	false positives, total = 16)
	22	C10140.xlsx	(false negatives, total = 15;	false positives, total = 13)
	23	C10146.xlsx	(false negatives, total = 9;	false positives, total = 9)
	24	C10147.xlsx	(false negatives, total = 2;	false positives, total = 0)
	25	C10159.xlsx	(false negatives, total = 10;	false positives, total = 5)
```

If you see the same output with all three options then it means that this experiment has been successfully reproduced.

# References
* Nagy G. TANGO-DocLab web tables from international statistical sites, (Troy_200), 1, ID: Troy_200_1. [link](http://tc11.cvc.uab.es/datasets/Troy_200_1)
* Embley D., Krishnamoorthy M., Nagy G., & Seth S. (2016). Converting heterogeneous statistical tables on the web to searchable databases. Int. J. on Document Analysis and Recognition, 19(2), 119-138. [link](https://link.springer.com/article/10.1007/s10032-016-0259-1)
* Shigarov A., Paramonov V., Belykh P., & Bondarev A. (2016) Rule-Based Canonicalization of Arbitrary Tables in Spreadsheets. Proc. 22nd Int. Conf. on Information and Software Technologies, pp. 78-91. [link](http://link.springer.com/chapter/10.1007/978-3-319-46254-7_7)
* Shigarov A. (2017a) “TabbyXL: Experiment Data”, Mendeley Data, v1. [link](http://dx.doi.org/10.17632/448jdx7gcr.1)
* Shigarov A., Mikhailov A. (2017b) Rule-Based Spreadsheet Data Transformation from Arbitrary to Relational Tables. Information Systems. Vol. 71, pp. 123-136. [link](https://doi.org/10.1016/j.is.2017.08.004)