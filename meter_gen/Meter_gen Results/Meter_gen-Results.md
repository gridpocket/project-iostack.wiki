| Column | Example | Description |
| ------ | ------- | ----------- |
| **date** | 2016-02-01T00:00:00+01:00 | when the data has been recorded |
| **index** | 255.89 | total of energy consumed since first recording (always increasing with time), (in W.h) |
| **sumHC** | 0.25589 | total of energy consumed since midnight in off-hours (in France, electricity is cheaper at night, to encourage people to flatten total country consumption), off-hours are for now fixed between 22h and 06h included for the Meter_gen, (in kW.h) |
| **sumHP** | 0.12345 | total of energy consumed since midnight in rush-hours (in France, electricity is more expansive at rush hours, to encourage people to flatten total country consumption), rush hours are for now fixed between 07h and 21h included for the Meter_gen, (in kW.h) |
| **type** | elec | `elec` when the meter is in a house using electrical heater, `gas` otherwise |
| **vid** | METER012345 | ID of the meter |
| **size** | 50 | surface of the house (in m²) |
| **temp** | 22.72 | recorded temperature (in °C) |
| **city** | Paris | where the meter is |
| **region** | 75 | region number of the city where the meter is (french regions have numbers from `01` to `95` and some exceptions (`2A`, `2B` and `971` to `976`) to identify them) |
| **lat** | 48.848158 | latitude of the meter |
| **long** | 2.327835 | longitude of the meter |


***

Created at:         2017-05-15  
Contributors :      Nathaël Noguès  
Last Modified time: 2017-05-15  
Last Modified by:   Nathaël Noguès  

