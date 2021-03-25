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
* [CRL](#crl) for running with [CRL2J](#with-crl2j) option

### in CRL
*[Download the ruleset](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example1/results/crl2j/rules.crl)*

```
import static ru.icc.td.tabbyxl.model.style.HorzAlignment.*

rule #1
	when
		cell c: !blank, t: text
	then
		set text t.replaceAll("\\n", "") to c
end

rule #2
  when
    cell c: cl == 1, !blank, !text.matches("(\\u005c[0-9]+)|([Uu]nit indicator)")
  then
    set tag "STUB" to c
    new label c
    set category c.tag to c.label
end

rule #3
  when
    cell corner: cl == 1, rt == 1
    cell c1: cl > corner.cr, rt == corner.rt, rb == corner.rb, text.matches(".*(([Uu]nit)|([Pp]ost [Oo]ffice)|([Cc]ode)|(CODE)|([Ss]tation)|(ANSI)|(ABBREVIATION)|([Aa]bbreviation)|([Pp]resident)|([Ff]ips)|(FIPS)).*")
    cell c2: cl == c1.cl, cr == c1.cr, !blank
  then
    set tag "STUB" + (c1.cl - 1) to c2
    new label c2
    set category c2.tag to c2.label
end

rule #4
  when
    cell corner: cl == 1, rt == 1
    cell c: cl > corner.cr, !blank, tag == null, rt >= corner.rt, rb <= corner.rb
  then
    set tag "HEAD" to c
    new label c
    set category c.tag to c.label
end

rule #5
  when
    cell c1: cl == 1, rt == 1
    cell c2: cl > c1.cr, rt > c1.rb, tag == null, !blank, !text.matches("\\u005c[0-9]+")
  then
    set tag "DATA" to c2
    new entry c2
end

rule #6
  when
    label l1: category.name.equals("STUB"), cell.rt > 1, !cell.style.font.bold
    label l2: category.name.equals("STUB"), !cell.style.font.bold, cell.rt > l1.cell.rb, cell.indent > l1.cell.indent
    no labels: category.name.equals("STUB"), !cell.style.font.bold, cell.rt > l1.cell.rb, cell.rb < l2.cell.rt, cell.indent >= l1.cell.indent, cell.indent < l2.cell.indent
    no cells: cl == 1, rt > l1.cell.rb, rb < l2.cell.rt, blank
  then
    set parent l1 to l2
end

rule #7
  when
    label l1: category.name.equals("STUB"), cell.rt > 1, cell.style.font.bold, cell.indent > 0, !cell.text.matches("([Uu]nited [Ss]tates)|([Tt]otal)")
    label l2: category.name.equals("STUB"), !cell.style.font.bold, cell.rt > l1.cell.rb, cell.indent == 0, parent == null
    no labels: category.name.equals("STUB"), cell.style.font.bold, cell.rt > l1.cell.rb, cell.rb < l2.cell.rt, cell.indent == l1.cell.indent
  then
    set parent l1 to l2
end

rule #8
  when
    label l1: category.name.equals("STUB"), cell.rt > 1, cell.style.horzAlignment == CENTER
    label l2: category.name.equals("STUB"), cell.rt > l1.cell.rb, cell.style.horzAlignment == GENERAL || cell.style.horzAlignment == LEFT, parent == null
    no labels: category.name.equals("STUB"), cell.rt > l1.cell.rb, cell.rb < l2.cell.rt, cell.style.horzAlignment == CENTER
  then
    set parent l1 to l2
end

rule #9
  when
    label l1: category.name.equals("STUB"), cell.rt == 1
    label l2: category.name.equals("STUB"), cell.rt > 1, parent == null
  then
    set parent l1 to l2
end

rule #10
  when
    label l1: category.name.matches("STUB([0-9])"), cell.rt == 1
    label l2: category.name.equals(l1.category.name), cell.rt > l1.cell.rb
  then
    set parent l1 to l2
end

rule #11
  when
    entry e
    label l: category.name.matches("STUB[0-9]?"), cell.rt == e.cell.rt, cell.rb == e.cell.rb
  then
    add label l to e
end

rule #12
  when
    label l1: category.name.equals("HEAD")
    label l2: category.name.equals("HEAD"), cell.rt > l1.cell.rb, cell.cl >= l1.cell.cl, cell.cr <= l1.cell.cr
    no labels: category.name.equals("HEAD"), cell.cl <= l2.cell.cl, cell.cr >= l2.cell.cr, cell.rb < l2.cell.rt, cell.rt > l1.cell.rb
  then
    set parent l1 to l2
end

rule #13
  when
    entry e
    label l: category.name.equals("HEAD"), cell.cl <= e.cell.cl, cell.cr >= e.cell.cr
    no labels: category.name.equals("HEAD"), cell.cl <= e.cell.cl, cell.cr >= e.cell.cr, cell.rt > l.cell.rb
  then
    add label l to e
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
