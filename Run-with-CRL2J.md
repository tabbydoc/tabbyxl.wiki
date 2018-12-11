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