This simple example demonstrates the main functionality of the software platform

# Contents

- [Source and target tables](#source-and-target-tables)
- [Reference ruleset](#reference-ruleset)
- [Pure CRL implementation](#pure-crl-implementation)
- [CRL-dialect for Drools implementation](#crl-dialect-for-Drools-implementation)
- [Steps to reproduce the example](#steps-to-reproduce-the-example)

# Source and target tables

The picture below illustrates two arbitrary tables (_a_) and (_c_) with the same layout features and their canonicalized versions (_b_) and (_d_).

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/simple_example.png" alt="Simple Example" width="400"/></p>

These tables satisfy the following assumptions: `1`,...,`n` are entries; `a1`,...,`am` are column labels of the category `A`; `b1`,...,`bk` are row labels of the category `B`.
The illustrative task consists in converting source tables like (_a_) and (_c_) to target tables like (_b_) and (_d_).

# Reference ruleset
A reference ruleset designed for this task contains only 7 rules that are executed in the following order:
(1) data cleansing, (2) entry generation, (3) label generation, (4) associating entries with column labels, 
(5) associating entries with row labels, (6) categorizing column labels, and (7) categorizing row labels.

Two possible implementations of this ruleset are presented below: 
* [Pure CRL](#pure-crl) for running with [CRL2J](run-with-crl2j)
* [CRL-dialect as DSL of Drools](#crl-dialect-as-dsl-of-drools) for running with [Drools](run-with-drools-dsl)

## Pure CRL implementation
```
import ru.icc.td.tabbyxl.model.*
import ru.icc.td.tabbyxl.model.style.*

rule #1
  when
    cell $c: $c.text == "NA"
  then
    set text "" to $c
end

rule #2
  when
    cell $c: ($c.cl % 2) == 0, !$c.blank
  then
    new entry $c
end

rule #3
  when
    cell $c: ($c.cl % 2) == 1
  then
    new label $c
end

rule #4
  when
    entry $e
    label $l: $l.cell.cr == $e.cell.cr
  then
    add label $l to $e
end

rule #5
  when
    entry $e
    label $l: $l.cell.rt == $e.cell.rt, $l.cell.cl == $e.cell.cl - 1
  then
    add label $l to $e
end

rule #6
  when
    label $l: $l.cell.rt == 1
  then
    set category "A" to $l
end

rule #7
  when
    label $l: $l.cell.rt > 1
  then
    set category "B" to $l
end
```

***

## CRL-dialect for Drools implementation
```
import ru.icc.td.tabbyxl.model.*
import ru.icc.td.tabbyxl.model.style.*

rule #1 lock-on-active
  when
    cell $c: $c.text == "NA"
  then
    set text "" to $c
    update $c
end

rule #2 lock-on-active
  when
    cell $c: ($c.cl % 2) == 0, !$c.blank
  then
    new entry $c
    update $c
end

rule #3 lock-on-active
  when
    cell $c: ($c.cl % 2) == 1
  then
    new label $c
    update $c
end

rule #4 no-loop true
  when
    entry $e
    label $l: $l.cell.cr == $e.cell.cr
  then
    add label $l to $e
end

rule #5 no-loop true
  when
    entry $e
    label $l: $l.cell.rt == $e.cell.rt, $l.cell.cl == $e.cell.cl - 1
  then
    add label $l to $e
end

rule #6 no-loop true
  when
    label $l: $l.cell.rt == 1
  then
    set category "A" to $l
end

rule #7 no-loop true
  when
    label $l: $l.cell.rt > 1
  then
    set category "B" to $l
end
```

## Steps to reproduce the example

Text