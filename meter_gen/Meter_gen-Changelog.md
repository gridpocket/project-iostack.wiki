# Major Version 4
(Command lines writen for version 3 are not working with the version 4)

## Minor Version 4.0

### Update 4.0.2
* 2017, May the 17th *
- Renamed everithing relative to longitude: `lng` (was `lon`, `long`, `ln`, `lng`... everywhere different)
- MetersType is now an option (without option is equivalent to `mixed`)

### Update 4.0.1
* 2017, May the 12th *
- Added temperature generation, using meteo config file
- Help message extracted out of javascript file
- Fixed consumption interpolation for months (was inverted)

### Release 4.0.0
* 2017, May the 5th *
- Command line format changed: Any parameter is like optional (`-metersNumber`, `-beginDate`, `-endDate`, `-interval`)
- Added `debug` printing option for showing progress and memory usage, by default, printing nothing
- Added constant to reduce small town sensors location radius
- Usage of configuration file containing command line parameters
- Renamed `separateFile` option as `separateDataBy`

# Major Version 3
(Change of main project developper)

## Minor Version 3.3

### Update 3.3.1
* 2017, May the 2nd *
- Added progress printing for monitoring progress, generated file size, and memory usage

### Release 3.3.0
* 2017, April the 28th *
- Added `maxFileSize` option
- Added `startID` and `lastID` options
- Added working test to test meter_gen with or without options

## Minor Version 3.1
* 2017, April the 26th *
- Fixed `separateFile` option

## Release Version 3
* 2017, April the 26th *
- Hard Refactor of meter_gen
- Increasing meter_gen speed
- Fixed multiple errors of meter_gen
- Extracted configurations to config files
- Rewrite of method to choose meters locations


# Older versions not recorded
* No more information *