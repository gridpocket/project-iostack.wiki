Meter_gen option **-metersNumber**, **-firstID** and **-lastID**:

From the usage message:

```
'-metersNumber [integer]':
	with 'integer' is 1 or more, represent the total number of meter all meter_gen processes will generate
```

```
'-firstID [integer]':
	with metersNumber > firstID >= 0, and firstID < lastID
	Meters ID will start from the specified ID
	Example: -firstID 30 > First ID will be METER00030, second will be METER00031 ...

	if no firstID specified, starting with id 0
```

```
'-lastID [integer]':
	with metersNumber >= lastID > 0, and lastID > firstID
	Meters ID will finish at lastID-1
	Example: -lastID 30 > Last generated meter ID will be METER00029

	if no lastID specified, finishing with id (metersNumber -1)
```
