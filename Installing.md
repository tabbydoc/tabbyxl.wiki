# Install

Download and install [Java SE Development Kit 8  or more](http://www.oracle.com/technetwork/java/javase/downloads).

You also can use [OpenJDK 8 or more](https://openjdk.java.net/install).

*Note that `TabbyXL` uses Java compiler included in JDK to compile Java code automatically generated from CRL rules with `CRL2J` option. This requires to use JDK, not JRE. However, JRE is enough to run `TabbyXL` with `Drools-DSL`,  `Drools`, or `Jess` option. In that case, you can use [Java SE Runtime Environment 8 or more](http://www.oracle.com/technetwork/java/javase/downloads).*

Download and unpack [`TabbyXLv1.0.3.zip`](https://github.com/tabbydoc/tabbyxl/releases/tag/v1.0.3).
This archive contains TabbyXL.jar, the executable JAR file of `TabbyXL`.

*Note that you can also build TabbyXL.jar (the required executable JAR file with dependencies) from the source code.*

# Build from the source code

First, you need to clone the project into your directory

```bash
git clone https://github.com/tabbydoc/tabbyxl.git
```

In order to build the executable JAR with dependencies, change to the project directory, where is pom.xml, and run the following command

```bash
mvn clean install
```

*We recommend you to use Apache Maven 3.0.5 or more and JDK 8 or more*

You may test the newly compiled and packaged JAR file with the following command:

```bash
java -jar target/TabbyXL-1.0.3-jar-with-dependencies.jar -input examples/data/smpl.xlsx -ruleset examples/rules/smpl.dslr -output examples/results
```

or run the testing script

```bash
./test.sh
```

On Windows use the batch file

```bash
test.bat
```

If the program prints at the end something like this

```
...
Total number of
	tables: 4
	cells: 105
	not empty cells: 99
	labels: 50
	entries: 51
	label-label pairs: 0
	entry-label pairs: 219
	category-label pairs: 50
	categories: 17
	label groups: 17

Statistics on the running time:
	Used option: CRL2J
	Ruleset translation time: 2377 ms
	Ruleset execution time (total for all tables): 20 ms
	Total time: 6653 ms

End timestamp: 2018-12-15 11:29:03.984
```
then it works.
