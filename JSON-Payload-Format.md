The JSON broadcast payload is as follows:

    `{  
        "readings":[{  
            "reading":123.45,
            "scale":"C",
            "probeName":"Bean Mass"
        },
        {
            "reading":23.45,
            "scale":"C",
            "probeName":"Ambient Room"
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
    }`  

It may be beneficial for computer-to-computer that the reading probe has a programmatically easy to check value, something to classify the probe (temperature, sound, humidity) then a sub-classified (bean mass, ambient as example temperature subtypes)?

Most entries should be obvious, but `VCC` is the battery value, `serverPort` is reserved for future use (plans are to allow connections back into the probe for command and control). The `debugData` is optional so not guaranteed to be present. The internal temperature is from the thermocouple amplifier, the error count is how many times the probe failed to return a reading and finally, `chipId` is simply the unique ID of the processor (useful if multiple systems are broadcasting).