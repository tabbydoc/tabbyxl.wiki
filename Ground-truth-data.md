The collected ground-truth data covers both the role and structural analysis. Their form is designed for human readability. Moreover, they are independent of the presence of critical cells in tables.

Each ground-truth (in the folder `data/gt`) table is accompanied with two recordsets: `ENTRIES` and `LABELS`. The first of them specifies entries. Each record presents an entry as a triple `<value, provenance, set of associated labels>`. For example, a fragment of `ENTRIES` recordset is shown below

|`ENTRY`|`PROVENANCE`|`LABELS`                      |
|-------|------------|------------------------------|
|`243`  |`T11`       |`"2002 [B11]", "balance [T4]"`|
|`2871` |`S11`       |`"2002 [B11]", "imports [S4]"`|

In `LABELS` recordset each record presents a label as a triple `<value, provenance, parent reference`> as demonstrated below

|`LABEL`  |`PROVENANCE`|`PARENT`              |
|---------|------------|----------------------|
|`balance`|`T4`        |`other ict goods [R3]`|
|`imports`|`S4`        |`other ict goods [R3]`|