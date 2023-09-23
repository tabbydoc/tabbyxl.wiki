# SAUS200

## CRL rules

```java
import static ru.icc.td.tabbyxl.model.style.HorzAlignment.*

rule #1
  when
    cell c: !blank, t: text
  then
    set text t.replaceAll("\\n", "") to c
end

rule #2
  when
    cell c: cl == 1, rt > 1, text.matches("[Uu]nit indicator")
  then
    set tag "HEAD1" to c
    new label c
    set category c.tag to c.label
end

rule #3
  when
    cell c1: tag == "HEAD1"
    cell c2: cl > 1, rt == c1.rt, !blank, !tagged
  then
    set tag "HEAD1" to c2
    new label c2
    set category c2.tag to c2.label
end

rule #4
  when
    cell c: cl == 1, !blank, !tagged, !text.matches("(\\u005c[0-9]+)|([Uu]nit indicator)")
  then
    set tag "STUB" to c
    new label c
    set category c.tag to c.label
end

rule #5
  when
    cell corner: cl == 1, rt == 1
    cell c1: cl > corner.cr, rt == corner.rt, rb == corner.rb, text.matches(".*(([Uu]nit)|([Pp]ost [Oo]ffice)|([Cc]ode)|(CODE)|([Ss]tation)|(ANSI)|(ABBREVIATION)|([Aa]bbreviation)|([Pp]resident)|([Ff]ips)|(FIPS)).*")
    cell c2: cl == c1.cl, cr == c1.cr, !blank, !tagged
  then
    set tag "STUB" + (c1.cl - 1) to c2
    new label c2
    set category c2.tag to c2.label
end

rule #6
  when
    cell corner: cl == 1, rt == 1
    cell c1: cl > corner.cr, rb <= corner.rb, !blank, !tagged
    cell c2: cl > corner.cr, rt == c1.rb + 1, rb <= corner.rb, (cl <= c1.cl && c1.cr < cr ) || ( cl < c1.cl && c1.cr <= cr ), !blank, !tagged
  then
    set tag "HEAD1" to c2
    new label c2
    set category c2.tag to c2.label
end

rule #7
  when
    cell corner: cl == 1, rt == 1
    cell c: cl > corner.cr, !blank, !tagged, rt >= corner.rt, rb <= corner.rb
  then
    set tag "HEAD" to c
    new label c
    set category c.tag to c.label
end

rule #8
  when
    cell c1: cl == 1, rt == 1
    cell c2: cl > c1.cr, rt > c1.rb, tag == null, !blank, !text.matches("\\u005c[0-9]+")
  then
    set tag "DATA" to c2
    new entry c2
end

rule #9
  when
    label l1: category.name.equals("STUB"), cell.rt > 1, !cell.style.font.bold
    label l2: category.name.equals("STUB"), !cell.style.font.bold, cell.rt > l1.cell.rb, cell.indent > l1.cell.indent
    no labels: category.name.equals("STUB"), !cell.style.font.bold, cell.rt > l1.cell.rb, cell.rb < l2.cell.rt, cell.indent >= l1.cell.indent, cell.indent < l2.cell.indent
    no cells: cl == 1, rt > l1.cell.rb, rb < l2.cell.rt, blank, !tagged
  then
    set parent l1 to l2
end

rule #10
  when
    label l1: category.name.equals("STUB"), cell.rt > 1, cell.style.font.bold, cell.indent > 0, !cell.text.matches("([Uu]nited [Ss]tates)|([Tt]otal)")
    label l2: category.name.equals("STUB"), !cell.style.font.bold, cell.rt > l1.cell.rb, cell.indent == 0, parent == null
    no labels: category.name.equals("STUB"), cell.style.font.bold, cell.rt > l1.cell.rb, cell.rb < l2.cell.rt, cell.indent == l1.cell.indent
  then
    set parent l1 to l2
end

rule #11
  when
    label l1: category.name.equals("STUB"), cell.rt > 1, cell.style.horzAlignment == CENTER
    label l2: category.name.equals("STUB"), cell.rt > l1.cell.rb, cell.style.horzAlignment == GENERAL || cell.style.horzAlignment == LEFT, parent == null
    no labels: category.name.equals("STUB"), cell.rt > l1.cell.rb, cell.rb < l2.cell.rt, cell.style.horzAlignment == CENTER
  then
    set parent l1 to l2
end

rule #12
  when
    label l1: category.name.equals("STUB"), cell.rt == 1
    label l2: category.name.equals("STUB"), cell.rt > 1, parent == null
  then
    set parent l1 to l2
end

rule #13
  when
    label l1: category.name.matches("STUB([0-9])"), cell.rt == 1
    label l2: category.name.equals(l1.category.name), cell.rt > l1.cell.rb
  then
    set parent l1 to l2
end

rule #14
  when
    entry e
    label l: category.name.matches("STUB[0-9]?"), cell.rt == e.cell.rt, cell.rb == e.cell.rb
  then
    add label l to e
end

rule #15
  when
    label l1: category.name.equals("HEAD")
    label l2: category.name.equals("HEAD"), cell.rt > l1.cell.rb, cell.cl >= l1.cell.cl, cell.cr <= l1.cell.cr
    no labels: category.name.equals("HEAD"), cell.cl <= l2.cell.cl, cell.cr >= l2.cell.cr, cell.rb < l2.cell.rt, cell.rt > l1.cell.rb
  then
    set parent l1 to l2
end

rule #16
  when
    label l1: category.name.equals("HEAD1"), cell.cl == 1
    label l2: category.name.equals("HEAD1"), cell.cl > 1
  then
    set parent l1 to l2
end

rule #17
  when
    entry e
    label l: category.name.equals("HEAD"), cell.cl <= e.cell.cl, cell.cr >= e.cell.cr
    no labels: category.name.equals("HEAD"), cell.cl <= e.cell.cl, cell.cr >= e.cell.cr, cell.rt > l.cell.rb
  then
    add label l to e
end

rule #18
  when
    entry e
    label l: category.name.equals("HEAD1"), cell.cl <= e.cell.cl, cell.cr >= e.cell.cr
  then
    add label l to e
end
```