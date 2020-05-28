This simple example demonstrates the main functionality of the software platform

## Contents

- [Overview](#overview)
- [Ruleset](#ruleset)
  - [in CRL](#in-crl)
  - [in DRL](#in-drl)
- [Steps to reproduce](#steps-to-reproduce)
  - [with Drools](#with-drools)
  - [with CRL2J](#with-crl2j)
  - [with MvnGen](#with-mvngen)

## Overview

The picture below illustrates three arbitrary tables (_a_, _b_, and _d_) with the same layout features and their canonicalized versions (_c_ and _e_).

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/example2.svg" alt="Example 2" width="700"/></p>

These tables satisfy the following assumptions: `1`,`2`,...,`n` (numbers) are entries; `a`,`b`,...,`l` (Latin letters) are labels. Any two labels originated from cells placed either in one row or in one column belong to one group `Gi`.

The illustrative task consists in converting source tables like (_a_, _b_, and _d_) to target tables like (_c_ and _e_) as shown in the picture.

*[Download the example tables](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example2/data/tables.xlsx)*

## Ruleset

A reference ruleset designed for this task contains only 7 rules that are executed in the following order:
1. Generate row labels;
2. Generate column labels;
3. Generate entries;
4. Group row labels;
5. Group column labels;
6. Associate entries with row labels;
7. Associate entries with column labels.

Two possible implementations of this ruleset are presented below: 
* [CRL](#crl) for running with [CRL2J](#with-crl2j) option
* [DRL](#drl) for running with [Drools](#with-drools) option

### in CRL
*[Download the ruleset](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example2/results/crl2j/rules.crl)*

```
rule #1
  when
    cell corner: cl == 1, rt == 1, blank
    cell c: cr <= corner.cr, rt > corner.rb, !blank, !tagged
  then
    set tag "stub" to c
    new label c
end

rule #2
  when
    cell corner: cl == 1, rt == 1, blank
    cell c: rb <= corner.rb, cl > corner.cr, !blank, !tagged
  then
    set tag "head" to c
    new label c
end

rule #3
  when
    cell corner: cl == 1, rt == 1, blank
    cell c: cl > corner.cr, rt > corner.rb, !tagged
  then
    set tag "body" to c
    new entry c
end

rule #4
  when
    cell c1: tag == "stub"
    cell c2: tag == "stub", cl == c1.cl, cr == c1.cr
  then
    group c1.label with c2.label
end

rule #5
  when
    cell c1: tag == "head"
    cell c2: tag == "head", rt == c1.rt, rb == c1.rb
  then
    group c1.label with c2.label
end

rule #6
  when
    cell c1: tag == "stub"
    cell c2: tag == "body", rt >= c1.rt, rb <= c1.rb
  then
    add label c1.label to c2.entry
end

rule #7
  when
    cell c1: tag == "head"
    cell c2: tag == "body", cl >= c1.cl, cr <= c1.cr
  then
    add label c1.label to c2.entry
end
```

### in DRL
*[Download the ruleset](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example2/results/drools/rules.drl)*

```
import ru.icc.td.tabbyxl.model.*

rule "#1" salience -1 lock-on-active
  when
    corner: CCell(cl == 1, rt == 1, blank);
    c: CCell(cr <= corner.cr, rt > corner.rb, !blank, !tagged);
  then
    c.setTag("stub");
    insert(c.newLabel());
    update(c);
end

rule "#2" salience -1 lock-on-active
  when
    corner: CCell(cl == 1, rt == 1, blank);
    c: CCell(rb <= corner.rb, cl > corner.cr, !blank, !tagged);
  then
    c.setTag("head");
    insert(c.newLabel());
    update(c);
end

rule "#3" salience -1 lock-on-active
  when
    corner: CCell(cl == 1, rt == 1, blank);
    c: CCell(cl > corner.cr, rt > corner.rb, !tagged);
  then
    c.setTag("body");
    insert(c.newEntry());
    update(c);
end

rule "#4"  salience -2 no-loop true
  when
    c1: CCell(tag == "stub");
    c2: CCell(tag == "stub", cl == c1.cl, cr == c1.cr);
  then
    c2.getLabel().group(c1.getLabel());
end

rule "#5" salience -2 no-loop true
  when
    c1: CCell(tag == "head");
    c2: CCell(tag == "head", rt == c1.rt, rb == c1.rb);
  then
     c2.getLabel().group(c1.getLabel());
end

rule "#6" salience -3 no-loop true
  when
    c1: CCell(tag == "stub");
    c2: CCell(tag == "body", rt >= c1.rt, rb <= c1.rb);
  then
    c2.getEntry().addLabel(c1.getLabel());
end

rule "#7" salience -3 no-loop true
  when
    c1: CCell(tag == "head");
    c2: CCell(tag == "body", cl >= c1.cl, cr <= c1.cr);
  then
    c2.getEntry().addLabel(c1.getLabel());
end
```

## Steps to reproduce

**Step 1.** Download and install [Java SE Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.

> Note that `TabbyXL` uses Java compiler included in JDK to compile Java code automatically generated from CRL rules with `CRL2J` option. This requires to use JDK, not JRE. However, JRE is enough for reproducing this experiment with `Drools-DSL`,  `Drools`, or `Jess` option. In that case, you can use [Java SE Runtime Environment 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.

**Step 2.** Download and unpack [zip archive](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example2.zip) that contains the data files of this example into your directory.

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

> If you see this message, then, please, check that you run `java` included in JDK. You also can try to use `"%JAVA_HOME%/bin/java"` instead of `java` as follows.

```bash
"%JAVA_HOME%/bin/java" -jar TabbyXL-1.1.0-jar-with-dependencies.jar -input data/tables.xlsx -ruleset results/crl2j/rules.crl -output results/crl2j/extracted
```

See the extracted data in the output directory `results/crl2j/extracted`.

### with MvnGen

**Step 6.3.** In order to create a Maven project containing the source code generated from the CRL ruleset, run the executable JAR with the following command:

```bash
java -cp TabbyXL-1.1.0-jar-with-dependencies.jar ru.icc.td.tabbyxl.MvnGen results/crl2j/rules.crl myapp
```

> Please, check that you run `java` included in JDK. You also can try to use `"%JAVA_HOME%/bin/java"` instead of `java` .

See the created project in the output directory `myapp`.

The created project has the directory structure in accordance with Maven conventions as follows:
```
+-- src/
¦   L-- main/
¦       L-- java/
¦           +-- generated/
¦           ¦   +-- TableConsumer1.java <generated from Rule1>
¦           ¦   +-- ...
¦           ¦   L-- TableConsumer7.java <generated from Rule7>
¦           L-- SpreadsheetTableCanonicalizer.java <Main-class>
L-- pom.xml <POM file>
```

> Note that each rule of a source ruleset is translated from CRL to a separate Java class (`*.java` file). All generated classes implement `Consumer<T>`, a common functional interface provided by Java that represents a procedure with a single argument. Each class has a single method, `accept(T t)`, that performs an operation corresponding to a source rule on the given table. For example, a rule and the generated source code of the corresponding operation are shown below:

```
when
    cell corner: cl == 1, rt == 1, blank
    cell c: cr <= corner.cr, rt > corner.rb, !blank, !tagged
then
    set tag "stub" to c
    new label c
```

```java
@Override
public void accept(CTable table) {
    Iterator<CCell> cornerIterator = table.getCells();
    while (cornerIterator.hasNext()) {
        CCell corner = cornerIterator.next();
        if ((corner.getCl() == 1) && (corner.getRt() == 1) && (corner.isBlank())) {
            Iterator<CCell> cIterator = table.getCells();
            while (cIterator.hasNext()) {
                CCell c = cIterator.next();
                if ((c.getCr() <= corner.getCr()) && (c.getRt() > corner.getRb()) && (!c.isBlank()) && (!c.isTagged())) {
                    c.setTag("stub");
                    c.newLabel();
                }
            }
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
> To build the required executable JAR file with dependencies from the source code, 
preliminary, you should download and install [Apache Maven](https://maven.apache.org).

See the results of the building executable application (JAR file) in the direcory `myapp/target`

Test the executable application (JAR file) as follows:
```bash
java -jar target/SpreadsheetTableExtractorApp-1.0-SNAPSHOT-jar-with-dependencies.jar ../data/tables.xlsx >> results.log
```

See results in `myapp/results.log` file.
