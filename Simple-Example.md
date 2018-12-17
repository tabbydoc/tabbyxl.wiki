This simple example demonstrates the main functionality of the software platform

# Contents

- [Source and target tables](#source-and-target-tables)
- [Reference ruleset](#reference-ruleset)
- [CRL implementation](#crl-implementation)
- [CRL-dialect implementation](#crl-dialect-implementation)
- [Steps to reproduce the example](#steps-to-reproduce-the-example)

# Source and target tables

The picture below illustrates two arbitrary tables (_a_) and (_c_) with the same layout features and their canonicalized versions (_b_) and (_d_).

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/simple_example.png" alt="Simple Example" width="600"/></p>

These tables satisfy the following assumptions: `1`,...,`n` are entries; `a1`,...,`am` are column labels of the category `A`; `b1`,...,`bk` are row labels of the category `B`.
The illustrative task consists in converting source tables like (_a_) and (_c_) to target tables like (_b_) and (_d_).

# Reference ruleset
A reference ruleset designed for this task contains only 7 rules that are executed in the following order:
(1) data cleansing, (2) entry generation, (3) label generation, (4) associating entries with column labels, 
(5) associating entries with row labels, (6) categorizing column labels, and (7) categorizing row labels.

Two possible implementations of this ruleset are presented below: 
* [CRL implementation](#crl-implementation) for running with [CRL2J](#with-crl2j) option
* [CRL-dialect implementations](#crl-dialect-implementation) for running with [Drools-DSL](#with-drools-dsl) option

## CRL implementation
```
import ru.icc.td.tabbyxl.model.*
import ru.icc.td.tabbyxl.model.style.*

rule #1
  when
    cell $c: $c.text == "NA"
  then
    set text "" to $c
end

rule #2
  when
    cell $c: ($c.cl % 2) == 0, !$c.blank
  then
    new entry $c
end

rule #3
  when
    cell $c: ($c.cl % 2) == 1
  then
    new label $c
end

rule #4
  when
    entry $e
    label $l: $l.cell.cr == $e.cell.cr
  then
    add label $l to $e
end

rule #5
  when
    entry $e
    label $l: $l.cell.rt == $e.cell.rt, $l.cell.cl == $e.cell.cl - 1
  then
    add label $l to $e
end

rule #6
  when
    label $l: $l.cell.rt == 1
  then
    set category "A" to $l
end

rule #7
  when
    label $l: $l.cell.rt > 1
  then
    set category "B" to $l
end
```

***

## CRL-dialect implementation
```
import ru.icc.td.tabbyxl.model.*
import ru.icc.td.tabbyxl.model.style.*

rule #1 lock-on-active
  when
    cell $c: $c.text == "NA"
  then
    set text "" to $c
    update $c
end

rule #2 lock-on-active
  when
    cell $c: ($c.cl % 2) == 0, !$c.blank
  then
    new entry $c
    update $c
end

rule #3 lock-on-active
  when
    cell $c: ($c.cl % 2) == 1
  then
    new label $c
    update $c
end

rule #4 no-loop true
  when
    entry $e
    label $l: $l.cell.cr == $e.cell.cr
  then
    add label $l to $e
end

rule #5 no-loop true
  when
    entry $e
    label $l: $l.cell.rt == $e.cell.rt, $l.cell.cl == $e.cell.cl - 1
  then
    add label $l to $e
end

rule #6 no-loop true
  when
    label $l: $l.cell.rt == 1
  then
    set category "A" to $l
end

rule #7 no-loop true
  when
    label $l: $l.cell.rt > 1
  then
    set category "B" to $l
end
```

## Steps to reproduce the example

**Step 1.** Download and install [Java SE Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.

*Note that `TabbyXL` uses Java compiler included in JDK to compile Java code automatically generated from CRL rules with `CRL2J` option. This requires to use JDK, not JRE. However, JRE is enough for reproducing this experiment with `Drools-DSL`,  `Drools`, or `Jess` option. In that case, you can use [Java SE Runtime Environment 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.*

**Step 2.** Download and unpack zip archive that contains the data files into your directory.

**Step 3.** Download and unpack [`TabbyXLv1.0.3.zip`](https://github.com/tabbydoc/tabbyxl/releases/tag/v1.0.3) into this directory.

*Note that you can also build TabbyXL.jar (the required executable JAR file with dependencies) from [the source code](https://github.com/tabbydoc/tabbyxl/releases/tag/v1.0.3).*

**Step 4.** As a result you will get the following structure of your directory:
```
+-- data/
¦   +-- TangoDataset.xlsx
¦   L-- gt/
+-- results/
¦   +-- crl2j/
¦   ¦   +-- extracted/
¦   ¦   L-- rules.crl
¦   +-- drools-dsl/
¦   ¦   +-- config/
¦   ¦   ¦   +-- crl2.dsl
¦   ¦   ¦   L-- drools-dsl.properties
¦   ¦   +-- extracted/
¦   ¦   L-- rules.dslr
L-- TabbyXL.jar
```

**Step 5.** Change to your directory that contains the unpacked data and `TabbyXL`
```bash
cd <path to your directory>
```

**Step 6.** Run `TabbyXL` in your console as explained below.

## With CRL2J

**Step 6.1.** In order to obtain results, run the executable JAR with the following command:
```bash
java -jar TabbyXL.jar -input data/TangoDataset.xlsx -ruleset results/crl2j/rules.crl -ignoreSuperscript true -useCellText false -debuggingMode false -output results/crl2j/extracted -useShortNames true
```

*Note that, with this option, you should run `java` included in JDK, not JRE. Otherwise, you get the following message:*
```java
Exception in thread "main" java.lang.IllegalStateException
        at ru.icc.td.tabbyxl.crl2j.compiler.CharSequenceCompiler.<init>(CharSequenceCompiler.java:44)
        at ru.icc.td.tabbyxl.crl2j.RuleCodeGen.compileAllRules(RuleCodeGen.java:38)
        at ru.icc.td.tabbyxl.TabbyXL.loadCRL2J(TabbyXL.java:638)
        at ru.icc.td.tabbyxl.TabbyXL.runRulesetWithCRL2J(TabbyXL.java:648)
        at ru.icc.td.tabbyxl.TabbyXL.main(TabbyXL.java:487)
```

*If you see this message, then, please, check that you run `java` included in JDK. You also can try to use `"%JAVA_HOME%/bin/java"` instead of `java` as follows.*
```bash
"%JAVA_HOME%/bin/java" -jar TabbyXL.jar -input data/TangoDataset.xlsx -ruleset results/crl2j/rules.crl -ignoreSuperscript true -useCellText false -debuggingMode false -output results/crl2j/extracted -useShortNames true
```

See the extracted data in the output directory `results/crl2j/extracted`.

## With Drools-DSL

**Step 6.2.** In order to obtain results, run the executable JAR with the following command:
```bash
java -jar TabbyXL.jar -input data/TangoDataset.xlsx -ruleset results/drools-dsl/rules.dslr -ignoreSuperscript true -useCellText false -debuggingMode false -output results/drools-dsl/extracted -useShortNames true -ruleEngineConfig results/drools-dsl/config/drools-dsl.properties
```

*Note that the configuration file `results/drools-dsl/config/drools-dsl.properties` contains the reference to the DSL-specification `results/drools-dsl/config/crl2.dsl` in `DSL` attribute as shown below:*
```
RULE_SERVICE_PROVIDER = http://drools.org/
RULE_SERVICE_PROVIDER_IMPL = org.drools.jsr94.rules.RuleServiceProviderImpl
SOURCE = dslr
DSL = results/drools-dsl/config/crl2.dsl
```
*If you change the current directory for running the program then you should also put the correct reference to the DSL-specification in `DSL` attribute.*

See the extracted data in the output directory `results/drools-dsl/extracted`.