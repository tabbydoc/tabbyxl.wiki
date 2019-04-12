This example demonstrates a use case of our software platform for a practical application on populating a database with data of arbitrary tables used in government statistics. 

## Contents

- [Overview](#source-and-target-tables)
- [Sample data](#sample-data)
- [Ruleset](#ruleset)
- [Steps to reproduce](#steps-to-reproduce)

## Overview

The application we considered aimed at developing an interactive statistical atlas of the Irkutsk region (StatAtlas). 
It required extracting data from government statistical reports distributed by [IrkutskStat](http://irkutskstat.gks.ru) (Irkutsk Regional Committee of the Russian Federal State Statistics Service). This application is a part of the R&D project that was carried out for Irkutsk regional governance in 2018-19 years.

We used the software platform to transform tabular data from government statistical reports into the canonical form. The overall workflow of the application included several phases as shown in the diagram below.

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/statatlas_wf.svg" alt="StatAtlas WorkFlow" width="400"/></p>

> Diagram of the workflow for extracting, transforming, and loading data from statistical reports to StatAtlas database

Source data were presented as arbitrary tables in Word documents. All tables were extracted and converted to Excel format, using VBA macro. We also accompanied each table by two tags `$START` and `$END` for specifying its boundaries on the worksheet. We developed a ruleset in CRL format for recovering functional roles and relationships inside each table. All tables were transformed into relational ones by running the ruleset. Note that our software platform was used only in this phase of the workflow. As a result, all transformed tables were aggregated and converted to CSV format with geocoded names of territories and loaded into the database of StatAtlas. The loaded data can be visualized on maps as shown on the screenshot below.

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/statatlas_screenshot.png" alt="StatAtlas Screenshot" width="600"/></p>

> Screenshot of StatAtlas with visualization of data on emissions of sulfur dioxide extracted from IrkutskStat statistical reports, using TabbyXL

This example presents the ruleset used in the workflow. It also provides a sample of real tabular data extracted from a statistical report published by IrkutskStat for testing the ruleset.

## Sample data

*[Download the sample data](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example3/data/tables.xlsx)*

The sample data are a result of converting all tables from a statistical report to Excel format. The original data can be requested from Irkuskstat by the report code `061god`. It contains 148 tables describing air protection in Irkutsk region in the 2013 year. Note that we added some noise to numeric values in the tables included in the sample data.

The figure below illustrates an arbitrary table (left) as an example of a layout form being used in IrkutskStat reports. In the figure (right), you can also see a corresponding relational table in the canonical form that is generated as a result of the table transformation.

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/example3.svg" alt="Example 3" width="600"/></p>

> Figure depicts the layout form (left) of arbitrary tables extracted from reports and the corresponding canonical form (right)

The tables extracted from IrkutskStat reports satisfy the following assumptions:
1. There is a corner cell located on the 1st column and 1st row. The bottom border of this corner cell is also the bottom border of _the head part_ of a table.
2. Any cell located in the head part can contain only one "column" label (e.g. `h1`,`h2`,...,`h11` in the figure above). 
3. The labels originated from the head part can be read as paths of parent-child relationships (e.g. `h2|h4|h6` or `h3|h10` in the figure above). The cell of a child label is nested in the cell of the corresponding parent label (e.g. `h4` is the child of `h2` but `h4` is the parent of `h6`).
4. Any path of column labels belongs to the undefined category `HEAD`.
5. Any cell located in the first column under the corner cell (_the stub part_ of a table) can contain only one "row" label (`s1`,`s2`,...,`s9` in the figure above).
6. The labels originated from the stub part can be read as paths of parent-child relationships (e.g. `s1|s2|s3` or `s1|s7|s8` in the figure above). A child label is indicated by an indent relatively its parent label (e.g. the text in the cell with the child label `s2` is shifted by two whitespaces relatively the text in the cell with the corresponding parent label `s1`).
7. Any path of raw labels belongs to the undefined category `STUB`.
8. Any cell located in _the body part_ of a table (i.e. under the head and right the stub) can contain only one entry (`d1`, `d2`,...,`d56` in the figure above). 
9. Each entry is addressed by one path of column labels and one path of row labels (e.g. `d9` is addressed by two paths of labels: `h2|h4|h6` and `s1|s2|s3`).

The assumptions listed above allowed us to develop the ruleset for transforming tables to the canonical form.

## Ruleset

*[Download the ruleset](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example3/results/crl2j/rules.crl)*

The ruleset we used contains 7 rules expressed in CRL format as follows:

1. Generate "column" labels from cells located in the head part of a table.
```
rule #1
  when
    cell $corner : cl == 1, rt == 1
    cell $c : cl > 1, rb <= $corner.rb, !blank
  then
    set mark "Head" to $c
    new label $c
    set category "HEAD" to $c.label
end
```

2. Associate child "column" labels with parent ones.
```
rule #2
  when
    cell $c1 : mark == "Head"
    cell $c2 : mark == "Head", rt == $c1.rb + 1, ( $c1.cl <= cl && cr < $c1.cr ) || ( $c1.cl < cl  && cr <= $c1.cr )
  then
    set parent $c1.label to $c2.label
end
```

3. Generate "row" labels from cells located in the stub part of a table.
```
rule #3
  when
    cell $c : rt > 1, cl == 1, !blank
  then
    set mark "Stub" to $c
    new label $c
    set category "STUB" to $c.label
end
```

4. Associate child "row" labels with parent ones.
```
rule #4
  when
    cell $c1 : mark == "Stub"
    cell $c2 : mark == "Stub", rt > $c1.rt, indent == $c1.indent + 2
    no cells : mark == "Stub", indent == $c1.indent, rt > $c1.rt, rt < $c2.rt
  then
    set parent $c1.label to $c2.label
end
```

5. Generate entries.
```
rule #5
  when
    cell $c : cl > 1, rt > 1, mark == null, !blank
  then
    set mark "Data" to $c
    new entry $c
end
```

6. Associate entries with "column" labels.
```
rule #6
  when
    cell $c1 : mark == "Head", label.terminal
    cell $c2 : mark == "Data", cl == $c1.cl
  then
    add label $c1.label to $c2.entry
end
```

7. Associate entries with "row" labels.
```
rule #7
  when
    cell $c1 : mark == "Stub"
    cell $c2 : mark == "Data", rt == $c1.rt
  then
    add label $c1.label to $c2.entry
end
```

## Steps to Reproduce

**Step 1.** Download and install [Java SE Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.

*Note that `TabbyXL` uses Java compiler included in JDK to compile Java code automatically generated from CRL rules with `CRL2J` option. This requires to use JDK, not JRE. However, JRE is enough for reproducing this experiment with `Drools-DSL`,  `Drools`, or `Jess` option. In that case, you can use [Java SE Runtime Environment 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.*

**Step 2.** Download and unpack [zip archive](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example3.zip) that contains the data files of this example into your directory.

**Step 3.** Download and unpack [`tabbyxl-1.0.4.zip`](https://github.com/tabbydoc/tabbyxl/releases/tag/v1.0.4) into this directory.

*Note that you can also build `TabbyXL-1.0.4-jar-with-dependencies.jar` (the required executable JAR file with dependencies) from [the source code](https://github.com/tabbydoc/tabbyxl/releases/tag/v1.0.4) ([read the instruction on building with Apache Maven](https://github.com/tabbydoc/tabbyxl/blob/master/README.md#building-with-apache-maven)).*

**Step 4.** As a result you will get the following structure of your directory:
```
+-- data/
¦   L-- tables.xlsx
+-- results/
¦   +-- crl2j/
¦       +-- extracted/ 
¦       L-- rules.crl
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