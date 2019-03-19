This example demonstrates a use case of our software platform for a practical application. 
The application aimed at developing an interactive statistical atlas of the Irkutsk region. 
It required data from government statistical reports distributed by [Irkutskstat](http://irkutskstat.gks.ru) (Irkutsk Regional Committee of the Russian Federal State Statistics Service).

We used the software platform to transform tabular data from government statistical reports into the canonical form. The overall workflow included the following phases:

1. Source data were presented as arbitrary tables in semi-structured documents (Word files). All tables were extracted and converted to Excel format, using VBA macro. We also accompanied each table by two tags `$START` and `$END` for specifying its boundaries on the worksheet.
2. Then we developed a ruleset in CRL format for recovering functional roles and relationships inside each table. All tables were transformed from the arbitrary to the relational form by running the ruleset. Note that our software platform was used only in phase 2 of the workflow. 
3. As a result, all transformed tables were converted to CSV format with geocoding names of territories and loaded into the database of StatAtlas.

This example presents the ruleset used in the workflow. It also provides a sample of real tabular data extracted from a statistical report published by Irkutskstat for testing the ruleset.

The sample data are a result of converting a statistical report to Excel format. The original data can be requested from Irkuskstat by the report code `061god`. It contains 148 tables describing air protection in Irkutsk region in the 2013 year. Note that we added noise to numeric data of the tables.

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
    cell $corner : cl == 1, rt == 1
    cell $c : cl > 1, rb <= $corner.rb, !blank
  then
    set mark "Head" to $c
    new label $c
    set category "ColumnHeading" to $c.label
end


rule #2
  when
    cell $c1 : mark == "Head"
    cell $c2 : mark == "Head", rt == $c1.rb + 1, ( $c1.cl <= cl && cr < $c1.cr ) || ( $c1.cl < cl  && cr <= $c1.cr )
  then
    set parent $c1.label to $c2.label
end


rule #3
  when
    cell $c : rt > 1, cl == 1, !blank
  then
    set mark "Stub" to $c
    new label $c
    set category "RowHeading" to $c.label
end

rule #4
  when
    cell $c : cl > 1, rt > 1, mark == null, !blank
  then
    set mark "Data" to $c
    new entry $c
end

rule #5
  when
    cell $c1 : mark == "Stub"
    cell $c2 : mark == "Stub", rt > $c1.rt, indent == $c1.indent + 2
    no cells : mark == "Stub", indent == $c1.indent, rt > $c1.rt, rt < $c2.rt
  then
    set parent $c1.label to $c2.label
end

rule #6
  when
    cell $c1 : mark == "Head", label.terminal
    cell $c2 : mark == "Data", cl == $c1.cl
  then
    add label $c1.label to $c2.entry
end

rule #7
  when
    cell $c1 : mark == "Stub"
    cell $c2 : mark == "Data", rt == $c1.rt
  then
    add label $c1.label to $c2.entry
end
```

*[Download the rules](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example1/results/crl2j/rules.crl)*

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