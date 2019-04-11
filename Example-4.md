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

### for the Form 1
```
import ru.icc.td.tabbyxl.model.*

rule #1
    when
        cell corner: rt == 1, cl == 1
        cell c: cl > corner.cr, rb <= corner.rb
    then
        new label c
        set category "Head" to c.label
end

rule #2
    when
        label l1
        label l2: cell.rt == l1.cell.rb + 1, cell.cl >= l1.cell.cl, cell.cr <= l1.cell.cr
    then
        set parent l1 to l2
end

rule #3
    when
        cell corner: rt == 1, cl == 1
        cell c: rt > corner.rb, cr <= corner.cr
    then
        new label c
        set category corner.text to c.label
end

rule #4
    when
        label l1: cell.cl == 1
        label l2: cell.cl == 2, l1.cell.rt <= cell.rt, cell.rb <= l1.cell.rb
    then
        set parent l1 to l2
end

rule #5
    when
        cell corner: rt == 1, cl == 1
        cell c: rt > corner.rb, cl > corner.cl, rt != rb
    then
        split c
end

rule #6
    when
        cell corner: rt == 1, cl == 1
        cell c: rt > corner.rb, cl > corner.cr
    then
        new entry c
end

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
```
import ru.icc.td.tabbyxl.model.*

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

