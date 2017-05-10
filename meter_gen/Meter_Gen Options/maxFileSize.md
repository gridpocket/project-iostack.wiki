Meter_gen option **-maxFileSize**:

From the usage message:

```
'-maxFileSize [size]': (cannot be cumulated with separateDataBy)
	will generate multiple files such as no generated files is bigger than the maxFileSize

	maxFilSize parameter is an integer followed by 'k', 'M' or 'G' (like '5G' meaning 5 GigaBytes)
	Note that '-maxFileSize 1M' = '-maxFileSize 1024k',
			  '-maxFileSize 1G' = '-maxFileSize 1024M'
	Minimum: 1k (1 kB)
	Maximum: 8388608G (8,388,608 GB)
```


***

Created at:         2017-05-10  
Contributors :      Nathaël Noguès  
Last Modified time: 2017-05-10  
Last Modified by:   Nathaël Noguès