# Welcome to the SummaryCreator wiki!

SummaryCreator collects time series data from `.csv` and meteorological data from `.xml` files, evaluates them and writes the result to an `.xlsx` file.

## Usage

To use the SummaryCreator, you have to create a configuration file where the options and different input and output files are defined.

### Example

```
{
	"meteo": [
		{
			"resource": "file:///C:/Data/Meteo/2018.05.03.forecast.pl.xml"
		}
	],
	"energy": [
		{
			"format": "Sel",
			"resource": "file:///C:/Data/Energy/PlugSocket.csv"
		}
	],
	"summary": [
		{
			"resource": "file:///C:/Data/Summary/Summary.xlsx",
			"sheet": "Time Series Data",
			"row": 4
		}
	]
}
```

### Explanations

**meteo**: Meteo time series data

- `Resource`: Must be a valid uri to a local or remote source

**energy**: Energy time series data

- `format`: Specify the file content format. Possible values are `Sel`, `Selv2` and `Selv3`. Find more information's under 'Energy Source Formats'
- `Resource`: Must be a valid uri to a local or remote source

**summary**: The data are written to the files specified here

- `resource`: Must be a valid uri to a local source
- `sheet`: The work sheet where the result should be saved
- `row`: The row in the work sheet with the id's, to link a row with an sensor id

### Energy Source Formats

#### Sel Specification

The content format of **Sel** is a csv file and is defined as follow:

```
DateTime (Local Time);Serial number;Active Energy Import Total;Unit;Active Energy Import Tariff 1;Unit;Active Energy Import Tariff 2;Unit
10.12.2019 00:01:22;4226187;10317435;Wh;;;;;
10.12.2019 00:06:04;4226187;10317435;Wh;;;;;
10.12.2019 00:11:05;4226187;10317435;Wh;;;;;
```

#### Selv2 Specification

The content format of **Selv2** is a csv file and is defined as follow:

```
value,capturedAt
40221074.98668111,2018-12-15 23:00:00
40221365.958002366,2018-12-15 23:15:00
40221633.98666889,2018-12-15 23:30:00
```

Additionally the file name must follow the following structure, so the sensor id can be extracted:

```dbdata_6F5CBF4A-FCF2-4E67-99A6-3AAA3D9C8F11.csv```


#### Selv3 Specification

The content format of **Selv3** is a json file and is defined as follow:

```
{
	"data": [
		{
			"Active Energy Import": 67870006.90643704,
			"timestamp": 1598911200
		},
		{
			"Active Energy Import": 67870759.90990916,
			"timestamp": 1598912100
		}
	]
}
```

This content can only be downloaded from a url with the following with the following structure, so the sensor id can be extracted: `https://api.sel.energy/api_v1/timeseries/6F5CBF4A-FCF2-4E67-99A6-3AAA3D9C8F11/Any/`

### Run

`SummaryCreator.exe` is self contained and can be run on the command line with the following command:

```<path-to-file>/SummaryCreator.exe <path-to-config-file>```