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

The picture below illustrates three arbitrary tables (_a_, _b_, and _d_) with the same layout features and their canonicalized versions (_c_ and _e_).

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/example2.png" alt="Example 2" width="700"/></p>

These tables satisfy the following assumptions: `1`,`2`,...,`n` (numbers) are entries; `a`,`b`,...,`l` (latin letters) are labels. Any two labels originated from cells placed either in one row or in one column belong to one group `Gi`.

The illustrative task consists in converting source tables like (_a_, _b_, and _d_) to target tables like (_c_ and _e_) as shown in the picture.

*[Download the example tables](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example2/data/tables.xlsx)*

## Reference Ruleset

A reference ruleset designed for this task contains only 7 rules that are executed in the following order:
(1) data cleansing, (2) entry generation, (3) label generation, (4) associating entries with column labels, 
(5) associating entries with row labels, (6) categorizing column labels, and (7) categorizing row labels.

Two possible implementations of this ruleset are presented below: 
* [CRL implementation](#crl-implementation) for running with [CRL2J](#with-crl2j) option
* [DRL implementation](#drl-implementation) for running with [Drools](#with-drools) option

### CRL Implementation
```
import ru.icc.td.tabbyxl.model.*

rule #1
  when
    cell $corner: cl == 1, rt == 1, blank
    cell $c: rb <= $corner.rb, cl > $corner.cr, ! blank, ! marked
  then
    set mark "@ColLabel" to $c
    new label $c
end

rule #2
  when
    cell $corner: cl == 1, rt == 1, blank
    cell $c: cr <= $corner.cr, rt > $corner.rb, ! blank, ! marked
  then
    set mark "@RowLabel" to $c
    new label $c
end

rule #3
  when
    cell $corner: cl == 1, rt == 1, blank
    cell $c: cl > $corner.cr, rt > $corner.rb, ! marked
  then
    set mark "@Entry" to $c
    new entry $c
end

rule #4
  when
    cell $c1: mark == "@RowLabel"
    cell $c2: mark == "@RowLabel", cl == $c1.cl, cr == $c1.cr
  then
    group $c1.label with $c2.label
end

rule #5
  when
    cell $c1: mark == "@ColLabel"
    cell $c2: mark == "@ColLabel", rt == $c1.rt, rb == $c1.rb
  then
    group $c1.label with $c2.label
end

rule #6
  when
    cell $c1: mark == "@RowLabel"
    cell $c2: mark == "@Entry", rt >= $c1.rt, rb <= $c1.rb
  then
    add label $c1.label to $c2.entry
end

rule #7
  when
    cell $c1: mark == "@ColLabel"
    cell $c2: mark == "@Entry", cl >= $c1.cl, cr <= $c1.cr
  then
    add label $c1.label to $c2.entry
end
```

*[Download the rules](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example2/results/crl2j/rules.crl)*

### DRL Implementation
```
import ru.icc.td.tabbyxl.model.*

rule "#1" salience -1 lock-on-active
  when
    $corner: CCell(cl == 1, rt == 1, blank);
    $c: CCell(rb <= $corner.rb, cl > $corner.cr, ! blank, ! marked);
  then
    $c.setMark("@ColLabel");
    insert($c.newLabel());
    update($c);
end

rule "#2" salience -1 lock-on-active
  when
    $corner: CCell(cl == 1, rt == 1, blank);
    $c: CCell(cr <= $corner.cr, rt > $corner.rb, ! blank, ! marked);
  then
    $c.setMark("@RowLabel");
    insert($c.newLabel());
    update($c);
end

rule "#3" salience -1 lock-on-active
  when
    $corner: CCell(cl == 1, rt == 1, blank);
    $c: CCell(cl > $corner.cr, rt > $corner.rb, ! marked);
  then
    $c.setMark("@Entry");
    insert($c.newEntry());
    update($c);
end

rule "#4"  salience -2 no-loop true
  when
    $c1: CCell(mark == "@RowLabel");
    $c2: CCell(mark == "@RowLabel", cl == $c1.cl, cr == $c1.cr);
  then
    $c2.getLabel().group($c1.getLabel());
end

rule "#5" salience -2 no-loop true
  when
    $c1: CCell(mark == "@ColLabel");
    $c2: CCell(mark == "@ColLabel", rt == $c1.rt, rb == $c1.rb);
  then
     $c2.getLabel().group($c1.getLabel());
end

rule "#6" salience -3 no-loop true
  when
    $c1: CCell(mark == "@RowLabel");
    $c2: CCell(mark == "@Entry", rt >= $c1.rt, rb <= $c1.rb);
  then
    $c2.getEntry().addLabel($c1.getLabel());
end

rule "#7" salience -3 no-loop true
  when
    $c1: CCell(mark == "@ColLabel");
    $c2: CCell(mark == "@Entry", cl >= $c1.cl, cr <= $c1.cr);
  then
    $c2.getEntry().addLabel($c1.getLabel());
end
```

*[Download the rules](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example2/results/drools/rules.drl)*

## Steps to Reproduce the Example

**Step 1.** Download and install [Java SE Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.

*Note that `TabbyXL` uses Java compiler included in JDK to compile Java code automatically generated from CRL rules with `CRL2J` option. This requires to use JDK, not JRE. However, JRE is enough for reproducing this experiment with `Drools-DSL`,  `Drools`, or `Jess` option. In that case, you can use [Java SE Runtime Environment 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.*

**Step 2.** Download and unpack [zip archive](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example2.zip) that contains the data files of this example into your directory.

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