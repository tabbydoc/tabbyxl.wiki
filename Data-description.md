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