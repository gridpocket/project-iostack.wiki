Meter_gen option **-beginDate**, **-endDate** and **-interval**:

From the usage message:

```
'-beginDate [yyyy/mm/dd as string]':
	The first date data will be generated at (basically at 00h00:00 of this date)
```

```
'-endDate [yyyy/mm/dd as string]':
	No data will be after this date (except the data at endDate at 00h00:00 if data should be generated at this exact time)
	endDate should be after beginDate (or equal if you need only 1 data by meter)
```

```
'-interval [integer]':
	Specify the number of minutes between 2 data of the same meter.
	interval should be 1 at minimum
```


***

Created at:         2017-05-10  
Contributors :      Nathaël Noguès  
Last Modified time: 2017-05-10  
Last Modified by:   Nathaël Noguès