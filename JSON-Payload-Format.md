The JSON broadcast payload is as follows:  
```json
{
  "readings":[{  
    "reading":123.45,
    "scale":"C",
    "probeName":"Bean Mass",
    "probeType":0,
    "probeSubType":0
  },
  {
    "reading":23.45,
    "scale":"C",
    "probeName":"Ambient Room",
    "probeType":0,
    "probeSubType":3
  }],
  "systemInformation":{
    "VCC":3.3,
    "serverPort":80
  },
  "debugData":{  
    "minimumInternal":12.34,  
    "maximumInternal":98.76,  
    "BROADCAST_RATE":15,  
    "PROBE_RATE":1,  
    "probeReadingErrorCount":0,  
    "chipId":1234567  
  }  
}
```   

It seems beneficial for computer-to-computer that the reading probe has a programmatically easy to check value, so I've gone with a type and subtype approach, type options are currently:  
```
temperature: 0
humidity: 1
```

Temperature sub-types:
```
beanMass: 0
airInlet: 1
airExhaust: 2
ambientRoom: 3
```

Humidity sub-types:
```
roaster: 0
room: 1
```

Most entries should be obvious, but `VCC` is the battery value, `serverPort` is reserved for future use (plans are to allow connections back into the probe for command and control).

The `debugData` is optional so not guaranteed to be present, and the key/value pairs are not guaranteed either, more could appear, some could vanish. The internal temperature is from the thermocouple amplifier, the error count is how many times the probe failed to return a reading and finally, `chipId` is simply the unique ID of the processor (useful if multiple systems are broadcasting).