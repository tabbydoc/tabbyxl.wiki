This example demonstrates a use case of our software platform for a practical application. 

## Contents

- [Overview](#source-and-target-tables)
- [Sample data](#sample-data)
- [Ruleset](#ruleset)
- [Steps to reproduce](#steps-to-reproduce)

## Overview

Industrial safety inspection

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/example4_uml.svg" alt="Example" width="350"/></p>

> A fragment of a conceptual model that was automatically built by using tabular data extracted from reports for the industrial safety inspection.

## Sample data

### for the Form 1

*[Download the sample data](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example4/form1/data/tables.xlsx)*

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/example4_form1.svg" alt="Example" width="500"/></p>

> Form 1

### for the Form 2

*[Download the sample data](https://github.com/tabbydoc/examples/blob/master/tabbyxl/example4/form2/data/tables.xlsx)*

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/example4_form2.svg" alt="Example" width="250"/></p>

> Form 2

## Ruleset

We developed two rulesets for both forms.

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