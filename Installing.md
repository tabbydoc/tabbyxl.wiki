# Install from binaries



# Install from sources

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

Total rule firing time: 91
```
then it works.
