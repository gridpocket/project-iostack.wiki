Meter_gen option **-temp**:

From the usage message:

```
'-temp ([boolean])':
	with boolean is like 'true'/'false' (string ignoring case, or boolean type in json config file)
	add external temperature of meter for each data (°C)
	(currently not working, all temperatures will be 20.00)

	Without boolean value, equivalent to '-temp true'
	If no option temp, equivalent to '-temp false'
	If temp option is enabled, -meteoFile should be set

	This option increases execution time proportionally to meters number to generate (lastID - startID),
	can spent many time and potentially make Javascript Heap memory overflow error (depending on your machine, startID and lastID options)
```


***

Created at:         2017-05-10  
Contributors :      Nathaël Noguès  
Last Modified time: 2017-05-10  
Last Modified by:   Nathaël Noguès