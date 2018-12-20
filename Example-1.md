This simple example demonstrates the main functionality of the software platform

## Contents

- [Source and Target Tables](#source-and-target-tables)
- [Reference Ruleset](#reference-ruleset)
  - [CRL Implementation](#crl-implementation)
  - [DRL Implementation](#drl-implementation)
- [Steps to Reproduce the Example](#steps-to-reproduce-the-example)
  - [with CRL2J](#with-crl2j)
  - [with Drools](#with-drools)

## Source and Target Tables

The picture below illustrates two arbitrary tables (_a_ and _c_) with the same layout features and their canonicalized versions (_b_ and _d_).

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/example1.png" alt="Example 1" width="600"/></p>

These tables satisfy the following assumptions: `1`,`2`,...,`n` are entries; `a1`,`a2`,...,`am` are column labels of the category `A`; `b1`,`b2`,...,`bk` are row labels of the category `B`.

The illustrative task consists in converting source tables like (_a_ and _c_) to target tables like (_b_ and _d_) as shown in the picture.

*[Download the example tables](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example1/data/tables.xlsx)*

## Reference Ruleset

A reference ruleset designed for this task contains only 7 rules that are executed in the following order:
1. Cleanse data (Remove "NA" values);
2. Generate entries; 
3. Generate labels; 
4. Associate entries with column labels; 
5. Associate entries with row labels;
6. Associate column labels with the category `A`;
7. Associate row labels with the category `B`.

Two possible implementations of this ruleset are presented below: 
* [CRL implementation](#crl-implementation) for running with [CRL2J](#with-crl2j) option
* [DRL implementation](#drl-implementation) for running with [Drools](#with-drools) option

### CRL Implementation
```
import ru.icc.td.tabbyxl.model.*

rule #1
  when
    cell $c: $c.text.matches("NA")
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

*[Download the rules](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example1/results/crl2j/rules.crl)*

### DRL Implementation
```
import ru.icc.td.tabbyxl.model.*

rule "#1" salience -1 lock-on-active
  when
    $c: CCell($c.text matches "NA");
  then
    $c.setText("");
    update($c);
end

rule "#2" salience -2 lock-on-active
  when
    $c: CCell(($c.cl % 2) == 0, !$c.blank);
  then
    insert($c.newEntry());
    update($c);
end

rule "#3" salience -2 lock-on-active
  when
    $c: CCell(($c.cl % 2) == 1);
  then
    insert($c.newLabel());
    update($c);
end

rule "#4" salience -3 no-loop true
  when
    $e : CEntry();
    $l: CLabel($l.cell.cr == $e.cell.cr);
  then
    $e.addLabel($l);
end

rule "#5" salience -3 no-loop true
  when
    $e : CEntry();
    $l: CLabel($l.cell.rt == $e.cell.rt, $l.cell.cl == $e.cell.cl - 1);
  then
    $e.addLabel($l);
end

rule "#6" salience -4 no-loop true
  when
    $l: CLabel($l.cell.rt == 1);
  then
    $l.setCategory("A");
end

rule "#7" salience -4 no-loop true
  when
    $l: CLabel($l.cell.rt > 1);
  then
    $l.setCategory("B");
end
```

*[Download the rules](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example1/results/drools/rules.drl)*

## Steps to Reproduce the Example

**Step 1.** Download and install [Java SE Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.

*Note that `TabbyXL` uses Java compiler included in JDK to compile Java code automatically generated from CRL rules with `CRL2J` option. This requires to use JDK, not JRE. However, JRE is enough for reproducing this experiment with `Drools-DSL`,  `Drools`, or `Jess` option. In that case, you can use [Java SE Runtime Environment 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.*

**Step 2.** Download and unpack [zip archive](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example1.zip) that contains the data files of this example into your directory.

**Step 3.** Download and unpack [`tabbyxl-1.0.4.zip`](https://github.com/tabbydoc/tabbyxl/releases/tag/v1.0.4) into this directory.

*Note that you can also build `TabbyXL-1.0.4-jar-with-dependencies.jar` (the required executable JAR file with dependencies) from [the source code](https://github.com/tabbydoc/tabbyxl/releases/tag/v1.0.4) ([read the instruction on building with Apache Maven](https://github.com/tabbydoc/tabbyxl/blob/master/README.md#building-with-apache-maven)).*

**Step 4.** As a result you will get the following structure of your directory:
```
+-- data/
¦   L-- tables.xlsx
+-- results/
¦   +-- crl2j/
¦   ¦   +-- extracted/ 
¦   ¦   L-- rules.crl
¦   +-- drools/
¦       +-- extracted/ 
¦       +-- config/
¦       ¦   L-- drools.properties
¦       L-- rules.drl
L-- TabbyXL-1.0.4-jar-with-dependencies.jar
```

**Step 5.** Change to your directory that contains the unpacked data and `TabbyXL`
```bash
cd <path to your directory>
```

**Step 6.** Run `TabbyXL` in your console as explained below.

### with CRL2J

**Step 6.1.** In order to obtain results, run the executable JAR with the following command:

```bash
java -jar TabbyXL-1.0.4-jar-with-dependencies.jar -input data/tables.xlsx -ruleset results/crl2j/rules.crl -output results/crl2j/extracted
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
"%JAVA_HOME%/bin/java" -jar TabbyXL-1.0.4-jar-with-dependencies.jar -input data/tables.xlsx -ruleset results/crl2j/rules.crl -output results/crl2j/extracted
```

See the extracted data in the output directory `results/crl2j/extracted`.

### with Drools

**Step 6.2.** In order to obtain results, run the executable JAR with the following command:

```bash
java -jar TabbyXL-1.0.4-jar-with-dependencies.jar -input data/tables.xlsx -ruleset results/drools/rules.drl -output results/drools/extracted -ruleEngineConfig results/drools/config/drools.properties
```

See the extracted data in the output directory `results/drools/extracted`.