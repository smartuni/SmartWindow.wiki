## Table Constraction

* ID		INT primary key	Auto_increment,  -- ID-No to find newist Value
* Zeitstempel	TIMESTAMP unique not null,	 -- Time of the Value
* Wert		BOOL/FLOAT not null default TRUE -- Value as boolean or float

## Bool Tables:
* Modus -- 0:Manuel 1:Automatic
* ManOpen -- Manuel opening 0:Deaktivated 1:Activated
* ManClose -- Manuel closing 0:Deaktivated 1:Activated
* StateWindow -- 0:closed 1:opend

## Float Tables:
**Sensor Values**
 * InTemp -- Inside Temperature
 * OutTemp -- Outside Temperature
 * InHum -- Inside Humidity
 * OutHum -- Outside Humidity
 * Air -- Air Quality
 * Wind -- Wind Strength 
 * Sound -- Noise

**Limit Values**
 * MinTemp -- Minimum Temperature
 * MaxTemp -- Maximum Temperature
 * MinHum -- Minimum Humidity
 * MaxHum -- Maximum Humidity
 * MaxAir -- Maximum Air Quality
 * MaxWind -- Maximum Wind Strength
 * MaxSound -- Maximum Noise