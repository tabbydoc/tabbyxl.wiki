TabbyXL is a software platform aiming at rule-based converting data from arbitrary spreadsheet tables to flat file databases. It provides a flexible [table object model](table-object-model) and a [domain-specific rule-based language](CRL-Language) for table analysis and interpretation. The model serves to represent some layout, style, and content features of arbitrary tables. The formal language enables expressing rules to analyze and interpret such features, depending on some goals of spreadsheet data transformation and extraction.

## Architecture

## Functionality

The software platform enables developing programs for spreadsheet data extraction and transformation,
supporting the following functions:
* _Cell cleansing_ is intended to correct an inaccurate layout and content of a hand-coded table: 
`merge` combines two adjacent cells when they share one border.
* _Role analysis_ aims at recovering _entries_ (data values) and _labels_ (keys) as functional data items presented in a table.
* _Structural analysis_ enables recovering pairs of two kinds: entry-label and label-label.
* _Interpretation_ serves to recover label-category pairs.