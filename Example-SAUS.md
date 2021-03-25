This example demonstrates how the software platform can be applied to extract data from spreadsheet tables of government statistics in real-world settings

## Contents

- [Overview](#overview)
- [Ruleset](#ruleset)
  - [in CRL](#in-crl)
- [Steps to reproduce](#steps-to-reproduce)
  - [with MvnGen](#with-mvngen)

## Overview

We demonstrate the applicability of the software platform for extracting data items and their relationships from spreadsheet tables of SAUS (The 2010 Statistical Abstract of the United States) corpora. Note, many of these tables have a complex structure that prevents statistical facts containing in them be automatically indexing and querying. (See a sample of such structure in the picture below).

![A table fragment from SAUS corpora](https://github.com/tabbydoc/images/blob/master/tabbyxl/example_saus_sample1.svg "A table fragment from SAUS corpora")

Originally, 1369 of SAUS tables was collected and published by Chen and Cafarella as a part of Senbazuru project [1]. Afterward George Nagy randomly selected 200 tables of them and published this subset [2]. This example aims to transforming all 200 tables of Nagy's subset to a canonical form. We made minor changes in them by removing empty columns and hidden columns that duplicate other visible columns. The modified subset is availbale as a part of this example [3].

### References
1. SAUS, http://dbgroup.eecs.umich.edu/project/sheets/datasets.html
2. Nagy's subset http://tc11.cvc.uab.es/datasets/Troy_200_1
3. Modified subset, https://github.com/tabbydoc/examples/blob/master/tabbyxl/example_saus/data/tables.xlsx

## Ruleset

A reference ruleset designed for this task contains only 7 rules that are executed in the following order:
1. Cleanse data (Remove "NA" values);
2. Generate entries; 
3. Generate labels; 
4. Associate entries with column labels; 
5. Associate entries with row labels;
6. Associate column labels with the category `A`;
7. Associate row labels with the category `B`.

Two possible implementations of this ruleset are presented below: 
* [DRL](#drl) for running with [Drools](#with-drools) option
* [CRL](#crl) for running with [CRL2J](#with-crl2j) option

### in DRL
*[Download the ruleset](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example1/results/drools/rules.drl)*

```
import ru.icc.td.tabbyxl.model.*

rule "#1" salience -1 lock-on-active
  when
    c: CCell(text matches "NA");
  then
    c.setText("");
    update(c);
end

rule "#2" salience -2 lock-on-active
  when
    c: CCell((cl % 2) == 0, !blank);
  then
    insert(c.newEntry());
    update(c);
end

rule "#3" salience -2 lock-on-active
  when
    c: CCell((cl % 2) == 1);
  then
    insert(c.newLabel());
    update(c);
end

rule "#4" salience -3 no-loop true
  when
    e : CEntry();
    l: CLabel(cell.cr == e.cell.cr);
  then
    e.addLabel(l);
end

rule "#5" salience -3 no-loop true
  when
    e : CEntry();
    l: CLabel(cell.rt == e.cell.rt, cell.cl == e.cell.cl - 1);
  then
    e.addLabel(l);
end

rule "#6" salience -4 no-loop true
  when
    l: CLabel(cell.rt == 1);
  then
    l.setCategory("A");
end

rule "#7" salience -4 no-loop true
  when
    l: CLabel(cell.rt > 1);
  then
    l.setCategory("B");
end
```

### in CRL
*[Download the ruleset](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example1/results/crl2j/rules.crl)*

```
rule #1
  when
    cell c: text.matches("NA")
  then
    set text "" to c
end

rule #2
  when
    cell c: (cl % 2) == 0, !blank
  then
    new entry c
end

rule #3
  when
    cell c: (cl % 2) == 1
  then
    new label c
end

rule #4
  when
    entry e
    label l: cell.cr == e.cell.cr
  then
    add label l to e
end

rule #5
  when
    entry e
    label l: cell.rt == e.cell.rt, cell.cl == e.cell.cl - 1
  then
    add label l to e
end

rule #6
  when
    label l: cell.rt == 1
  then
    set category "A" to l
end

rule #7
  when
    label l: cell.rt > 1
  then
    set category "B" to l
end
```

## Steps to reproduce

**Step 1.** Download and install [Java SE Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.

> Note that `TabbyXL` uses Java compiler included in JDK to compile Java code automatically generated from CRL rules with `CRL2J` option. This requires to use JDK, not JRE. However, JRE is enough for reproducing this experiment with `Drools-DSL`,  `Drools`, or `Jess` option. In that case, you can use [Java SE Runtime Environment 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.

**Step 2.** Download and unpack [zip archive](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example1.zip) that contains the data files of this example into your directory.

**Step 3.** Download and unpack [`tabbyxl-1.1.0.zip`](https://github.com/tabbydoc/tabbyxl/releases/tag/v1.1.0) into this directory.

> Note that you can also build `TabbyXL-1.1.0-jar-with-dependencies.jar` (the required executable JAR file with dependencies) from [the source code](https://github.com/tabbydoc/tabbyxl/releases/tag/v1.1.0) ([read the instruction on building with Apache Maven](https://github.com/tabbydoc/tabbyxl/blob/master/README.md#building-with-apache-maven)).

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
L-- TabbyXL-1.1.0-jar-with-dependencies.jar
```

**Step 5.** Change to your directory that contains the unpacked data and `TabbyXL`
```bash
cd <path to your directory>
```

**Step 6.** Run `TabbyXL` in your console as explained below.

### with Drools

**Step 6.1.** In order to obtain results, run the executable JAR with the following command:

```bash
java -jar TabbyXL-1.1.0-jar-with-dependencies.jar -input data/tables.xlsx -ruleset results/drools/rules.drl -output results/drools/extracted -ruleEngineConfig results/drools/config/drools.properties
```

See the extracted data in the output directory `results/drools/extracted`.

### with CRL2J

**Step 6.2.** In order to obtain results, run the executable JAR with the following command:

```bash
java -jar TabbyXL-1.1.0-jar-with-dependencies.jar -input data/tables.xlsx -ruleset results/crl2j/rules.crl -output results/crl2j/extracted
```

> Note that, with this option, you should run `java` included in JDK, not JRE. Otherwise, you get the following message:

```java
Exception in thread "main" java.lang.IllegalStateException
        at ru.icc.td.tabbyxl.crl2j.compiler.CharSequenceCompiler.<init>(CharSequenceCompiler.java:44)
        at ru.icc.td.tabbyxl.crl2j.RuleCodeGen.compileAllRules(RuleCodeGen.java:38)
        at ru.icc.td.tabbyxl.TabbyXL.loadCRL2J(TabbyXL.java:638)
        at ru.icc.td.tabbyxl.TabbyXL.runRulesetWithCRL2J(TabbyXL.java:648)
        at ru.icc.td.tabbyxl.TabbyXL.main(TabbyXL.java:487)
```

> If you see this message, then, please, check that you run `java` included in JDK. You also can try to use `"%JAVA_HOME%/bin/java"` instead of `java` as follows.*

```bash
"%JAVA_HOME%/bin/java" -jar TabbyXL-1.1.0-jar-with-dependencies.jar -input data/tables.xlsx -ruleset results/crl2j/rules.crl -output results/crl2j/extracted
```

See the extracted data in the output directory `results/crl2j/extracted`.

### with MvnGen

**Step 6.3.** In order to create a Maven project containing the source code generated from the CRL ruleset, run the executable JAR with the following command:

```bash
java -cp TabbyXL-1.1.0-jar-with-dependencies.jar ru.icc.td.tabbyxl.MvnGen results/crl2j/rules.crl myapp
```
> Please, check that you run `java` included in JDK. You also can try to use `"%JAVA_HOME%/bin/java"` instead of `java`.
> See the created project in the output directory `myapp`.

The created project has the directory structure in accordance with Maven conventions as follows:
```
+-- src/
¦   L-- main/
¦       L-- java/
¦           L-- generated/
¦           ¦   +-- TableConsumer1.java <generated from Rule1>
¦           ¦   +-- ...
¦           ¦   L-- TableConsumer7.java <generated from Rule7>
¦           L-- SpreadsheetTableCanonicalizer.java <Main-class>
L-- pom.xml <POM file>
```

> Note that each rule of a source ruleset is translated from CRL to a separate Java class (`*.java` file). All generated classes implement `Consumer<T>`, a common functional interface provided by Java that represents a procedure with a single argument. Each class has a single method, `accept(T t)`, that performs an operation corresponding to a source rule on the given table. For example, a rule and the generated source code of the corresponding operation are shown below:
```
when
    cell c: text.matches("NA")
then
    set text "" to c
```
```java
@Override
public void accept(CTable table) {
    Iterator<CCell> cIterator = table.getCells();
    while (cIterator.hasNext()) {
        CCell c = cIterator.next();
        if (c.getText().matches("NA")) {
            c.setText("");
        }
    }
}
```

**Step 6.4.** 

The created Maven project can be built by Apache Maven.

Go the project directory to `myapp` as follows:
```bash
cd myapp
```
Run Maven to get an executable application (JAR file) as follows:
```bash
mvn clean install
```
> To build the required executable JAR file with dependencies from the source code, preliminary, you should download and install [Apache Maven](https://maven.apache.org).

See the results of the building executable application (JAR file) in the direcory `myapp/target`

Test the executable application (JAR file) as follows:
```bash
java -jar target/SpreadsheetTableExtractorApp-1.0-SNAPSHOT-jar-with-dependencies.jar ../data/tables.xlsx >> results.log
```

See results in `myapp/results.log` file.
