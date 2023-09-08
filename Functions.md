BRIE provides a number of functions that allow:
- reading binary data
- printing values to stdout
- helping with doing all this.

## Reading Data
### open()
The utility takes one parameter that identifies a data source.

This function opens a data source and makes it a current data source. There can be only one current data source. If there is an existing current data source, a call to open() closes it and opens a new one.

If you run the utility in a REPL mode there is no current data source. You need to call open() to set one.
If you run the utility with only a single command-line argument indicating a script, the script need to call open() to set a data source.
If you run the utility to execute a script, you can set data sources in command-line arguments following the script. In this case you don't need to call function open() explicitly. The data source will be set by the utility automatically.

Calling functions operating on a current data source when the data source is not set will cause an error.

The name of data source is set according to the following rules:
1. If it has a pattern "sysvshmem:%d", the utility will try to attach to a SysV shared memory segment with a defined id.
2. Utility will try to open a file with a path defined in the parameter.
3. If the path does not points to a file, utility will try to attach to a Posix shared memory segment identified by the path.

Examples:
```
open('sysvshmem:1234') -- Attach to a SysV shared memory segment with id 1234
open('/tmp/data/mydata.bin') -- Opens a file
open('/segment.123') -- If there is no file on this path, it attaches to a Posix shared memory segment identified by the path
```

If function open() fails, it will generate an error and there is no current data source set.

### read()
This function gets a format string as a parameter and returns one or many values retrieved from a binary source.
Format string consists of data identifiers describing a type of each binary value. Data types are described [here].
For each integer data type there will be an integer number in the set of return values.
For each float data type - a float number.
For each string data type - a string. String can be either ASCII or UTF-16 string.
For each data struct - a Lua table containing values defined in the struct.
For each custom function - a value corresponding to the function's return value.
For each array - a Lua table with a sequence of values of the corresponding type.
The function does not return any value for the "void" data identifier.
See the page with data types for detailed descriptions and more examples.

Examples:
```
a1, a2, a3 = read('u8 u16 u32') -- Returns three integer values
t = read('i32#8') -- Returns a table (array) of integer values
h = read('header') -- Returns a table for a struct header
f1 = read('void#16 f64') -- Returns one 64-bit float value
```

The function retrieves values from a binary source starting at the current position. Position is set to 0 after opening a source. Each read() call moves the position. Function setpos() can change the current position in the source.





