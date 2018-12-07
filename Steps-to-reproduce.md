Download and install [Java SE Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.

*Note that `TabbyXL2` uses Java compiler included in JDK to compile Java code automatically generated from CRL rules with `CRL2J` option. This requires to use JDK, not JRE. However, JRE is enough for reproducing this experiment with `DROOLS-DSL` or `JESS` option. In that case, you can use [Java SE Runtime Environment 8](http://www.oracle.com/technetwork/java/javase/downloads) or more.*

Download and unpack zip archive that contains the experiment data files into your directory.
Download and unpack [`TabbyXL2v1.0.1.zip`](https://github.com/cellsrg/tabbyxl2/releases/tag/v1.0.1) into this directory.

*Note that you can also build TabbyXL2.jar, the required executable JAR with dependencies, from [the source code](https://github.com/cellsrg/tabbyxl2/tree/v1.0.1).*

As a result you will get the following structure of your directory:
```
+-- data/
¦   +-- TangoDataset.xlsx
¦   L-- gt/
+-- results/
¦   +-- crl2j/
¦   ¦   +-- extracted/
¦   ¦   +-- eval.log
¦   ¦   +-- results.log
¦   ¦   L-- rules.dsrl
¦   +-- drools-dsl/
¦   ¦   +-- config/
¦   ¦   ¦   +-- crl2.dsl
¦   ¦   ¦   L-- drools-dsl.properties
¦   ¦   +-- extracted/
¦   ¦   +-- eval.log
¦   ¦   +-- results.log
¦   ¦   L-- rules.dsrl
¦   L-- jess/
¦       +-- config/
¦       ¦   +-- lib/
¦       ¦   ¦   L-- [jess.jar]
¦       ¦   L-- jess.properties
¦       +-- extracted/
¦       +-- eval.log
¦       +-- results.log
¦       L-- rules.clp
+-- README.md
L-- TabbyXL2.jar
```

Change to your directory that contains the unpacked data and `TabbyXL2`
```bash
cd <path to your directory>
```
Run `TabbyXL2` in your console as explained below.
