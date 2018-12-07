Install [JESS](http://www.jessrules.com) firstly. Download it from [the official site](http://www.jessrules.com/jess/download.shtml). Unpack the library file `jess.jar` from the downloaded archive (`Jess71p2.zip`) and place it into the directory `results/jess/config/lib`.

In order to obtain results, run the executable JAR with the following command on Windows:
```bash
java -cp results/jess/config/lib/jess.jar;TabbyXL2.jar ru.icc.cells.ssdc.TabbyXL -input data/TangoDataset.xlsx -ruleset results/jess/rules.clp -ignoreSuperscript true -useCellText false -debuggingMode false -output results/jess/extracted -useShortNames true -ruleEngineConfig results/jess/config/jess.properties
```
Or run the executable JAR with the following command on Linux:
```bash
java -cp results/jess/config/lib/jess.jar:TabbyXL2.jar ru.icc.cells.ssdc.TabbyXL -input data/TangoDataset.xlsx -ruleset results/jess/rules.clp -ignoreSuperscript true -useCellText false -debuggingMode false -output results/jess/extracted -useShortNames true -ruleEngineConfig results/jess/config/jess.properties
```

See the extracted data in the output directory `results/jess/extracted`.

In order to evaluate the obtained results, run the executable JAR with the following command:
```bash
java -cp TabbyXL2.jar ru.icc.cells.ssdc.evaluation.Evaluator results/jess/extracted data/gt
```

See the results of the performance evaluation in the console output.