Meter_gen option **-metersType**:

From the usage message:

```
-metersType ['electric'/'elec', 'gas', 'mix'/'mixed']:
	Specify the meter type for all meters that will be generated.
	for 'mixed' type, there is for each meter a chance to be electric or gas.

	if no metersType option specified, meters will be generated like using 'mixed' type.
```

Meters type chance by specified option (according to France statistics)

| Option | Chance to be Electric | Chance to be Gas |
|:------:| ---------------------:| ----------------:|
| `electric` <br/> `elec` | 100 % | 0 % |
| `gas` | 0 % | 100 % |
| `mixed` <br/> `mix` | 25 % | 75 % |
