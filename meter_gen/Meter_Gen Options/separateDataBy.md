Meter_gen option **-separateDataBy**:

From the usage message:

```
'-separateDataBy [integer]': (cannot be cumulated with maxFileSize)
	If integer is 0: (separate data by users)
		To generate data in multiple files, as in each file there is all the data from only one meter
		(there will be as files as meters)

	If integer is 1 or more: (separate data by group of x dates)
		Generate multiple files as in each file, there is data for all users timed at [integer] different dates

	Without this separateDataBy or maxFileSize, all data will be generated in the same and only output file
```


***

Created at:         2017-05-10  
Contributors :      Nathaël Noguès  
Last Modified time: 2017-05-10  
Last Modified by:   Nathaël Noguès