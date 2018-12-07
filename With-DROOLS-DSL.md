In order to obtain results, run the executable JAR with the following command:
```bash
java -jar TabbyXL2.jar -input data/TangoDataset.xlsx -ruleset results/drools-dsl/rules.dslr -ignoreSuperscript true -useCellText false -debuggingMode false -output results/drools-dsl/extracted -useShortNames true -ruleEngineConfig results/drools-dsl/config/drools-dsl.properties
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
java -cp TabbyXL2.jar ru.icc.cells.ssdc.evaluation.Evaluator results/drools-dsl/extracted data/gt
```

See the results of the performance evaluation in the console output.