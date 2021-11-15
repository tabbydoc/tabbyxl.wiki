This example demonstrates a use case of our software platform for a practical application on generating ontologies from data of arbitrary tables used in industrial safety inspection.

## Contents

- [Overview](#source-and-target-tables)
- [Sample data](#sample-data)
- [Ruleset](#ruleset)
- [Steps to reproduce](#steps-to-reproduce)

## Overview

The application we considered aimed at developing software for generating conceptual models (e.g. class diagrams) from arbitrary tables presented in _Industrial Safety Inspection_ (ISI) reports. Such reports are originally presented as PDF documents. They describe technical diagnostics, analysis (including interpretation) of diagnostics results, calculation of durability and residual resource, etc. In Russia, industrial safety inspection is regulated by government law (FZ-116). The content and layout of ISI reports are specified by corporative standards of ISI services.

We used our platform to implemented software for extracting data from tables of ISI reports produced by the Irkutsk Institute for Chemical and Petrochemical Engineering (IrkutskNIIkhimmash). The overall workflow of the application included several phases as shown in the diagram below.

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/isi_wf.svg" alt="ISI WorkFlow" width="350"/></p>

> Diagram of the workflow for extracting, transforming, and loading data from ISI reports to ISI knowledge base

The extracted data (relational tables) enables us to generate fragments of a conceptual model as class diagrams in UML notation. See an example of a generated class diagram in the figure below. Note that the original class diagram was presented in Russian as well as ISI reports. We translated it in English only for this demonstration.

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/niikhimmash_example_uml.svg" alt="Example" width="350"/></p>

> A fragment of a conceptual model that was automatically built by using tabular data extracted from an ISI report

This example presents two rulesets used in the workflow. It also provides a sample of real tabular data extracted from ISI reports for testing the rulesets.

## Sample data

The sample data are a result of extracting tables from an ISI report originally presented in PDF format. 
This report contains 23 tables describing one inspected object (evaporator, heat exchanger). 
Note that we added some noise to data in these tables.
All tables can be separated into two types by their layout forms.

### Form 1

*[Download the sample data](https://github.com/tabbydoc/examples/blob/master/tabbyxl/niikhimmash_example/form1/data/tables.xlsx)*

The figure below illustrates an arbitrary table (left) as an example of Form 1 being used in ISI reports. In the figure (right), you can also see a corresponding relational table in the canonical form that is generated as a result of the table transformation.

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/niikhimmash_example_form1.svg" alt="Example" width="500"/></p>

> Figure depicts the first layout form type of arbitrary tables (Form 1) extracted from ISI reports (left) and the corresponding canonical form (right)

The tables extracted from ISI reports satisfy the following assumptions:
1. There is a corner cell located on the 1st column and 1st row. The bottom border of this corner cell is also the bottom border of _the head part_ of a table. Its right border is also the right border of _the stub part_ of the table.
2. Any cell located in the head part can contain only one "column" label (e.g. `h1`,`h2`,...,`h9` in the figure above). 
3. The labels originated from the head part can be read as paths of parent-child relationships (e.g. `h2|h3` or `h8|h9` in the figure above). The cell of a child label is nested by columns in the cell of the corresponding parent label (e.g. `h4` is the child of `h2`).
4. Any path of column labels belongs to the undefined category `HEAD`.
5. Any cell located in the stub part of a table can contain only one "row" label (e.g. `s1`,`s2`,...,`s5` in the figure above).
6. The labels originated from the stub part can be read as paths of parent-child relationships (e.g. `s3|s4` or `s3|s5` in the figure above). The cell of a child label is nested by rows in the cell of the corresponding parent label (e.g. `h4` is the child of `h2`). Moreover, only two consecutive columns constitute the stub part.
7. Any path of raw labels belongs to the named category defined by a value of the corner cell (e.g. `S` in the figure above).
8. Any cell located in _the body part_ of a table (i.e. under the head and right the stub) can contain only one entry (e.g. `d1`, `d2`,...,`d17` in the figure above). A merged cell can be considered as a set of tiles split by rows (e.g. `d16` in the figure above). Each tile can be considered as a separate cell with a duplicate of entry presented in the corresponding merged cell.
9. Each entry is addressed by one path of column labels and one path of row labels (e.g. `d17` is addressed by two paths of labels: `h8|h9` and `s3|s5`).

### Form 2

*[Download the sample data](https://github.com/tabbydoc/examples/blob/master/tabbyxl/niikhimmash_example/form2/data/tables.xlsx)*

The figure below illustrates an arbitrary table (left) as an example of Form 2 being used in ISI reports. In the figure (right), you can also see a corresponding relational table in the canonical form that is generated as a result of the table transformation.

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/niikhimmash_example_form2.svg" alt="Example" width="250"/></p>

> Figure depicts the second layout form type of arbitrary tables (Form 2) extracted from ISI reports (left) and the corresponding canonical form (right)

This form is a simple list of pairs, where keys (labels) are placed in the left column (e.g. `l1`,...,`l7` in the figure above) and their values (entries) are placed in the right column (e.g. `e1`,...,`e7` in the figure above).

## Ruleset

The assumptions listed above allowed us to develop two rulesets for transforming tables for both arbitrary forms to the canonical form.

### for Form 1

*[Download the ruleset](https://github.com/tabbydoc/examples/blob/master/tabbyxl/niikhimmash_example/form1/results/crl2j/rules.crl)*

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

### for Form 2

*[Download the ruleset](https://github.com/tabbydoc/examples/blob/master/tabbyxl/niikhimmash_example/form2/results/crl2j/rules.crl)*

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

**Step 2.** Download and unpack [zip archive](https://github.com/tabbydoc/examples/blob/master/tabbyxl/niikhimmash_example.zip) that contains the data files of this example into your directory.

**Step 3.** Download and unpack [`tabbyxl-1.1.0.zip`](https://github.com/tabbydoc/tabbyxl/releases/tag/v1.1.0) into this directory.

*Note that you can also build `TabbyXL-1.1.0-jar-with-dependencies.jar` (the required executable JAR file with dependencies) from [the source code](https://github.com/tabbydoc/tabbyxl/releases/tag/v1.1.0) ([read the instruction on building with Apache Maven](https://github.com/tabbydoc/tabbyxl/blob/master/README.md#building-with-apache-maven)).*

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
L-- TabbyXL-1.1.0-jar-with-dependencies.jar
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
java -jar TabbyXL-1.1.0-jar-with-dependencies.jar -input form1/data/tables.xlsx -ruleset form1/results/crl2j/rules.crl -output form1/results/crl2j/extracted -useShortNames true
```

**for the Form 2**
```bash
java -jar TabbyXL-1.1.0-jar-with-dependencies.jar -input form2/data/tables.xlsx -ruleset form2/results/crl2j/rules.crl -output form2/results/crl2j/extracted -useShortNames true
```

*Note that, with this option, you should run `java` included in JDK, not JRE.
Please, check that you run `java` included in JDK. You also can try to use `"%JAVA_HOME%/bin/java"` instead of `java` as follows.*

See the extracted data in the output directories `form1/results/crl2j/extracted` and `form2/results/crl2j/extracted`.

**Step 7.** Download and install [Personal Knowledge Base Designer (PKBD)](http://www.knowledge-core.ru/index.php?p=pkbd&lan=en).

**Step 8.** Run `PKBD`.

**Step 9.** Load resulted `TabbyXL` data via the following `PKBD` Top Menu: "File->Import->TabbyXL canonical Tables (.csv)"

<kbd><img src="https://github.com/tabbydoc/images/blob/master/pkbd/import_canonical_tables.png" alt="Import canonical tables" width="600"/></kbd>

> Figure depicts the call the TabbyXL integration module

**Step 9.1.** Select strategies for elements aggregation.

<kbd><img src="https://github.com/tabbydoc/images/blob/master/pkbd/aggregation_strategies.png" alt="Aggregation strategies" width="400"/></kbd>

> Figure depicts the selection of strategies for extracted elements aggregation

**Step 9.2.** Select importing elements.

<kbd><img src="https://github.com/tabbydoc/images/blob/master/pkbd/select_elements.png" alt="Select table elements" width="550"/></kbd>

> Figure depicts the selection of importing extracted elements

**Step 10.** Clarify importing elements.

<kbd><img src="https://github.com/tabbydoc/images/blob/master/pkbd/rvml_schema.png" alt="RVML schema tab" width="800"/></kbd>

> Figure depicts the preview of extracted elements in the form of a logical rule

**Step 11.** Generate source codes.

<kbd><img src="https://github.com/tabbydoc/images/blob/master/pkbd/clips_code.png" alt="CLIPS code tab" width="800"/></kbd>

> Figure depicts the preview of generated code of a knowledge base

[Here](http://www.knowledge-core.ru/downloads/pkbd/demos/importing-a-tabbyxl-file.avi) you can download a video describing steps 9-11.

A more detailed description of `PKBD` on the web-site: [www.knowledge-core.ru](http://www.knowledge-core.ru/index.php?lan=en).