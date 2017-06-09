** This option was removed for version v4.1.2 or Meter Gen. **

Meter_gen option **-separateDataBy**:

From the usage message:

```
'-separateDataBy [integer]':
	If integer is 0: (separate data by users)
		To generate data in multiple files, as in each file there is all the data from only one meter
		(there will be as files as meters)

	If integer is 1 or more: (separate data by group of x dates)
		Generate multiple files as in each file, there is data for all users timed at [integer] different dates

	Without this separateDataBy or maxFileSize, all data will be generated in the same only output file
	With separateDataBy and maxFileSize cumulated, data will be first separated by date (or by users), 
		and after, cut in multiple files to not be bigger than given maxFileSize
```