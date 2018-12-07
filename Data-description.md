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

### Files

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