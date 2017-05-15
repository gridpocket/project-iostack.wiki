Meter_gen option **-metersNumber**, **-startID** and **-lastID**:

From the usage message:

```
'-metersNumber [integer]':
	with 'integer' is 1 or more, represent the total number of meter all meter_gen processes will generate
```

```
'-startID [integer]':
	with metersNumber > startID >= 0, and startID < lastID
	Meters ID will start from the specified ID
	Example: -startID 30 > First ID will be METER00030, second will be METER00031 ...

	if no startID specified, starting with id 0
```

```
'-lastID [integer]':
	with metersNumber >= lastID > 0, and lastID > startID
	Meters ID will finish at lastID-1
	Example: -lastID 30 > Last generated meter ID will be METER00029

	if no lastID specified, finishing with id (metersNumber -1)
```


***

Created at:         2017-05-10  
Contributors :      Nathaël Noguès  
Last Modified time: 2017-05-10  
Last Modified by:   Nathaël Noguès