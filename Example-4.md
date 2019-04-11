This example demonstrates a use case of our software platform for a practical application. 

## Contents

- [Overview](#source-and-target-tables)
- [Sample data](#sample-data)
- [Ruleset](#ruleset)
- [Steps to reproduce](#steps-to-reproduce)

## Overview

Industrial safety inspection (ISI)

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/example4_uml.svg" alt="Example" width="350"/></p>

> A fragment of a conceptual model that was automatically built by using tabular data extracted from reports for the industrial safety inspection.

## Sample data

*[Download the sample data](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example3/data/tables.xlsx)*

The sample data are a result of extracting tables from an ISI report. 
The original data can be requested from Irkuskstat by the report code `061god`. It contains 148 tables describing air protection in Irkutsk region in the 2013 year. Note that we added some noise to numeric values in the tables included in the sample data.

All tables can be separated into two types by layout forms.

### for the Form 1

*[Download the sample data](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example4/form1/data/tables.xlsx)*

The figure below illustrates an arbitrary table (left) as an example of a layout form being used in ISI reports. In the figure (right), you can also see a corresponding relational table in the canonical form that is generated as a result of the table transformation.

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/example4_form1.svg" alt="Example" width="500"/></p>

> Figure depicts the first type of layout forms of arbitrary tables (Form 1) extracted from ISI reports (left) and the corresponding canonical form (right)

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

### for the Form 2

*[Download the sample data](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example4/form2/data/tables.xlsx)*

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/example4_form2.svg" alt="Example" width="250"/></p>

> Figure depicts the second type of layout forms of arbitrary tables (Form 2) extracted from ISI reports (left) and the corresponding canonical form (right)

## Ruleset

The assumptions listed above allowed us to develop two rulesets for transforming tables for both arbitrary forms to the canonical form.

### for the Form 1

*[Download the ruleset](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example4/form1/results/crl2j/rules.crl)*

The ruleset we used contains 7 rules expressed in CRL format as follows:

1. Generate and categorize "column" labels from cells located in the head part of a table.
```
rule #1
    when
        cell corner: rt == 1, cl == 1
        cell c: cl > corner.cr, rb <= corner.rb
    then
        new label c
        set category "Head" to c.label
end
```

2. Associate child "column" labels with parent ones.
```
rule #2
    when
        label l1
        label l2: cell.rt == l1.cell.rb + 1, cell.cl >= l1.cell.cl, cell.cr <= l1.cell.cr
    then
        set parent l1 to l2
end
```

3. Generate "row" labels from cells located in the stub part of a table.
```
rule #3
    when
        cell corner: rt == 1, cl == 1
        cell c: rt > corner.rb, cr <= corner.cr
    then
        new label c
        set category corner.text to c.label
end
```

4. Associate child "row" labels with parent ones.
```
rule #4
    when
        label l1: cell.cl == 1
        label l2: cell.cl == 2, l1.cell.rt <= cell.rt, cell.rb <= l1.cell.rb
    then
        set parent l1 to l2
end
```

5. Split merged cells located in the body part into tiles
```
rule #5
    when
        cell corner: rt == 1, cl == 1
        cell c: rt > corner.rb, cl > corner.cl, rt != rb
    then
        split c
end
```

6. Generate entries from cells located in the body part.
```
rule #6
    when
        cell corner: rt == 1, cl == 1
        cell c: rt > corner.rb, cl > corner.cr
    then
        new entry c
end
```

7. Associate entries with "column" and "row" labels.
```
rule #7
    when
        entry e
        label l1: cell.cl == e.cell.cl, terminal
        label l2: cell.rt <= e.cell.rt, e.cell.rb <= cell.rb, terminal
    then
        add label l1 to e
        add label l2 to e
end
```

### for the Form 2

*[Download the ruleset](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example4/form2/results/crl2j/rules.crl)*

The ruleset we used contains only 1 rule expressed in CRL format.
It generates labels from cells located in the left column and entries from cells located in the right column,
as well as associates entries with labels originated from the same rows.
```
rule #1
    when
        cell left: cl == 1
        cell right: cl == 2, rt == left.rt
    then
        new label left
        new entry right
        add label left.label to right.entry
end
```

## Steps to reproduce

**Step 1.** Download and install [Java SE Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.

*Note that `TabbyXL` uses Java compiler included in JDK to compile Java code automatically generated from CRL rules with `CRL2J` option. This requires to use JDK, not JRE. However, JRE is enough for reproducing this experiment with `Drools-DSL`,  `Drools`, or `Jess` option. In that case, you can use [Java SE Runtime Environment 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.*

**Step 2.** Download and unpack [zip archive](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example4.zip) that contains the data files of this example into your directory.

**Step 3.** Download and unpack [`tabbyxl-1.0.4.zip`](https://github.com/tabbydoc/tabbyxl/releases/tag/v1.0.4) into this directory.

*Note that you can also build `TabbyXL-1.0.4-jar-with-dependencies.jar` (the required executable JAR file with dependencies) from [the source code](https://github.com/tabbydoc/tabbyxl/releases/tag/v1.0.4) ([read the instruction on building with Apache Maven](https://github.com/tabbydoc/tabbyxl/blob/master/README.md#building-with-apache-maven)).*

**Step 4.** As a result, you will get the following structure of your directory:
```
+-- form1/
¦   +-- data/
¦   ¦   L-- tables.xlsx
¦   L-- results/
¦       +-- crl2j/
¦           +-- extracted/ 
¦           L-- rules.crl
+-- form2/
¦   +-- data/
¦   ¦   L-- tables.xlsx
¦   L-- results/
¦       +-- crl2j/
¦           +-- extracted/ 
¦           L-- rules.crl
L-- TabbyXL-1.0.4-jar-with-dependencies.jar
```

**Step 5.** Change to your directory that contains the unpacked data and `TabbyXL`
```bash
cd <path to your directory>
```

**Step 6.** Run `TabbyXL` in your console as explained below.

### with CRL2J

**Step 6.1.** In order to obtain results, run the executable JAR with the following commands:

**for the Form 1**
```bash
java -jar TabbyXL-1.0.4-jar-with-dependencies.jar -input form1/data/tables.xlsx -ruleset form1/results/crl2j/rules.crl -output form1/results/crl2j/extracted -useShortNames true
```

**for the Form 2**
```bash
java -jar TabbyXL-1.0.4-jar-with-dependencies.jar -input form2/data/tables.xlsx -ruleset form2/results/crl2j/rules.crl -output form2/results/crl2j/extracted -useShortNames true
```

*Note that, with this option, you should run `java` included in JDK, not JRE.
Please, check that you run `java` included in JDK. You also can try to use `"%JAVA_HOME%/bin/java"` instead of `java` as follows.*

See the extracted data in the output directories `form1/results/crl2j/extracted` and `form2/results/crl2j/extracted`.