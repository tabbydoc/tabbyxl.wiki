Source tables to be processed should be presented in XLSX (Excel) format.

Each source table should have an additional markup to locate it in Excel worksheet. 
Its upper left corner is denoted by the tag `$START`, and the bottom right corner is marked by the tag `$END`. 
In addition, a test table has accurately been decomposed into cells, i.e. physical and logical boundaries of its cells should coincide when it is possible. 

<p><img src="https://github.com/tabbydoc/images/blob/master/tabbyxl/data_req.png" alt="Located Table Sample" width="600"/></p>

_Note this allows avoiding steps for table detection and cell recognition._