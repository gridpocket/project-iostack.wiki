This is the main page from **GridPocket**'s **Meter_Gen** Wiki for **IOStack** Project !

# Meter_gen Options

| Opt | Parameter | Description |
|:-:|:------ |:----------- |
| * | -help <br/> -h | print help message instead of generating data |
| * | [-config \[.json file\]](Meter_gen-Option-Config) | Specify a file that contains parameters default values |
| * | [-out \[file path template\]](Meter_gen-Option-Out) | Specify generated file(s) path(s) |
| * | [-maxFileSize \[size\]](Meter_gen-Option-Maxfilesize) | Limit generated file size. If need more size, will create more files. |
|   | [-metersNumber \[integer\]](Meter_gen-Option-Metersnumber_startid_lastid) | with 'integer' is 1 or more, represent the total number of meter all meter_gen processes will generate |
| * | [-startID \[integer\]](Meter_gen-Option-Metersnumber_startid_lastid) | Meters ID will start from the specified ID |
| * | [-lastID \[integer\]](Meter_gen-Option-Metersnumber_startid_lastid) | Meters ID will finish at lastID-1 |
|   | [-beginDate \[yyyy/mm/dd as string\]](Meter_gen-Option-Date_interval) | The first date data will be generated at (basically at 00h00:00 of this date) |
|   | [-interval \[integer\]](Meter_gen-Option-Date_interval) | Specify the number of minutes between 2 data of the same meter. |
|   | [-endDate \[yyyy/mm/dd as string\]](Meter_gen-Option-Date_interval) | Last date data will be generated at (the last will be at 00h00:00 of this date) |
| * | [-metersType \["elec"/"electric"/"gas"/"mix"/"mixed"\]](Meter_gen-Option-Meterstype) | Specify the meter type for all meters that will be generated. |
| * | [-location (\[boolean\])](Meter_gen-Option-Location) | add location information for each data (city name, longitude and latitude of where the meter is) |
| * | [-temp (\[boolean\])](Meter_gen-Option-Temp) | add external temperature of meter for each data (°C) |
| * | -meteoFile \[.json file\] | Specity the path to the file containing meteo information for -temp option |
|   | -consumptionsFile \[.json file\] | Specify the path to the file containing consumption average and standard deviations |
|   | -climatFile \[.json file\] | Specity the path to the file containing climats information |
|   | -locationsFile \[.json file\] | Specify the path to the file containing locations information |
| * | [-debug (\[boolean\])](Meter_gen-Option-Debug) | Print information on console while generating (time spent, memory used, current progress and number of created files) |

_*Opt: optional parameter.  
Non optional parameters should be specified in command line or in config file for the meter_gen to work (except if `-help` option enabled, will always working)_

# Config Files

- [Climats](Meter_gen-Config-Climats)
- [Consumptions](Meter_gen-Config-consumptions)
- [Locations](Meter_gen-Config-Locations)
- [Meteo](Meter_gen-Config-Meteo)

# Generated Files

- [Generated data explanation](Meter_gen-Results)

# Version changelog

- [Current](Meter_gen-Changelog)
- [v4](Meter_gen-Changelog#major-version-4)
- [v3](Meter_gen-Changelog#major-version-3)