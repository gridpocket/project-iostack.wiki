Meter_gen option **-maxFileSize**:

From the usage message:

```
'-maxFileSize [size]':
	will cut generated files such as no file is generated bigger than the given maxFileSize

	maxFilSize parameter is an integer followed by 'k', 'M' or 'G' (like '5G' meaning 5 GigaBytes)
	Note that '-maxFileSize 1M' = '-maxFileSize 1024k',
			  '-maxFileSize 1G' = '-maxFileSize 1024M'
	Minimum: 1k (1 kB)
	Maximum: 8388608G (8,388,608 GB)
```