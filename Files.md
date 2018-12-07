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