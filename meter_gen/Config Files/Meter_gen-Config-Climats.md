The **climat.json** file is used by meter_gen to arrange consumption depending on the climat zone and seasons.

The file is formatted like following:
```
{
  "climats":{
    "ClimatName1":{
      "coldS":{"RatioAvg":0.66,"RatioStddev":1.24},
      "hotS":{"RatioAvg":0.84,"RatioStddev":1.13}
    },
    "ClimatName2":{ ... },
    ...
    "Others":{
      "coldS":{"RatioAvg":1,"RatioStddev":1},
      "hotS":{"RatioAvg":1,"RatioStddev":1}
    }
  },

  "climatZone":{
    "COUNTRY ID":{
      "ClimatName1":[ region1, region2, ... ],
      "ClimatName2":[ region1, region2, ... ],
      ...
      "Others":[ region1, region2, ... ]
    }
  }
}
```

**ClimatName** are everything you want, like "Mediterranean" or "Continental" for example.
**CountryID** is the 3 letters ISO denomination for country, like "FRA" or "USA" for example.
**region** are Region id; for France, are `01` to `95`, `971` to `976` or `2A`, `2B` for example.

***

Created at:         2017-05-10  
Contributors :      Nathaël Noguès  
Last Modified time: 2017-05-10  
Last Modified by:   Nathaël Noguès