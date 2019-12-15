TabbyXL is a software platform aiming at rule-based converting data from arbitrary spreadsheet tables to flat file databases. It provides a flexible [table object model](table-object-model) and a [domain-specific rule-based language](CRL-Language) for table analysis and interpretation. The model serves to represent some layout, style, and content features of arbitrary tables. The formal language enables expressing rules to analyze and interpret such features, depending on some goals of spreadsheet data transformation and extraction.

## Functionality

The software platform enables developing programs for spreadsheet data extraction and transformation,
supporting the following functions:
* _Cell cleansing_ is intended to correct an inaccurate layout and content of a hand-coded table.
* _Role analysis_ aims at recovering _entries_ (data values) and _labels_ (keys) as functional data items presented in a table.
* _Structural analysis_ enables recovering pairs of two kinds: entry-label and label-label.
* _Interpretation_ serves to recover label-category pairs.

## Architecture

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/architecture.png" alt="Architecture" width="700"/></p>

The architecture determines an interaction of the following main components:
* **Table Object Model** (**TOM**) is designed for representing both physical _cells_ and logical _data items_ of an arbitrary table. 
The model includes two interrelated layers: _physical_ (_syntactic_) represented by a collection of cells 
and _logical_ (_semantic_) that consists of three collections of _entries_ (values), _labels_ (keys), and _categories_ (concepts).
They are accessible through **TOM-Access API**, an application programming interface.
* **Spreadsheet-to-TOM converter** puts cells of an arbitrary table into the physical layer of a **TOM**-instance.
* **Table Analysis and Interpretation** (**TAI**) **Core** recovers the logical layer of the **TOM**-instance from its physical layer by performing one of two options:
* **Rule Engine** option executes a ruleset in an appropriate format with a JSR-94 compatible rule engine. The rule engine matches asserted facts (available data of the **TOM**-instance) against rules to create new facts (recovered data of the **TOM**-instance) and assert them into the working memory.
* **CRL2J** option provides CRL, a domain-specific language designed for expressing table analysis and interpretation rules. It uses **CRL-to-Java translator** to automatically generate Java source code from CRL rules and compile it to Java bytecode. The generated Java program recovers missing data of the **TOM**-instance.
* **Table Canonicalizer** generates a canonicalized version of the processed table from the recovered data of **TOM** logical layer.

## Version
1.1.0

## Authors

* Alexey O. Shigarov
* Vasiliy V. Khristyuk
* Andrey A. Mikhailov
* Viacheslav V. Paramonov

## License
Apache License, Version 2.0