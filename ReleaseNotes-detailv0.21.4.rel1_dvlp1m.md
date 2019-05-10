Sample text output for a specific programmed uSD.  

on mayfly:Some strange debug ... not investigated why ....
```text

---Boot. Build date:May 10 2019 11:47:02src\atlMayfly.cpp rel1_dvlp1m
Mayfly v0.5b Ram available:10064

Good BatV=4.62
Using ModularSensors Library version 0.21.4
---parseIni
Successfully connected to SD Card with card/slave select on pin 12
COMMON LoggerId Set: nh07k
COMMON Logging Interval(min): 5
COMMON LiIon Type: 1
COMMON Set TimeZone ; -8
COMMON tbd GEOGRAPHICAL_ID to "LCC45a2-181228_2035"
NETWORK WiFiId: was 'xxxx' now 'AzondeNetSsid'
PROVIDER Setting cloudId: data.enviroDIY.com
PROVIDER Setting registration token: 7b19191b-b3d6-416d-9e07-4fbe549f2493
PROVIDER Setting SamplingFeature: b918f150-4fff-424d-813a-a69a808a93b6
0:SampleNumber_UUID={0cf94fc8-a5d2-4fbe-82f2-2a81650575a8} match  & added.
1:Batt_UUID={2c58e64d-6b66-4d9e-b893-bfdb10b65426} match  & added.
2:Volt0_UUID={9e47e1aa-2ef6-4283-9a25-537cfd78b17b} match  & added.
3:VOLT1_UUID={ebddd4d7-562d-481b-8356-d1f464fc5685} match  & added.
4:INA219_MA_UUID={804be0c8-3dc0-4be6-9537-63fe8240e98f UUID not supported
5:INA219_VOLT_UUID={08b2e561-21fd-44cb-b429-c2be536c7bd9 UUID not supported
6:KellerNanolevel_Temp_UUID={7bc30855-ae08-4865-ab89-a8e17df93bfc} match  & added.
7:KellerNanolevel_Height_UUID={f40a9dff-2c54-43ae-a016-1c5095c188eb} match  & added.
8:MaximDS3231_Temp_UUID={3907922a-56fe-46f3-a56e-9de6b77d3679} match  & added.
Parse ini;  ms_cfg.ini
Error on line : 32
Battery LiIonType=1
 Thresholds USEABLE=3.60V LOW=3.70V MEDIUM=3.80V GOOD=3.90V
Set Sleep on modemSleepRqPin 23
Set HIGH/!reset modemResetPin 28
Logger timezone is set to UTC -8
RTC timezone is set to UTC
Start Time: 2019-05-10T11:32:43-08:00 TZ=-8
 Ram available:9756
A modem has been tied to this logger!

---NewReading-----------------------------
Lbatt_V=4.64
    Running a complete sensor update...

Raw Request >>> {0x01, 0x03, 0x00, 0x02, 0x00, 0x02, 0x65, 0xCB}
Raw Response (9 bytes) <<< {0x01, 0x03, 0x04, 0x3A, 0x66, 0xEC, 0xAF, 0x1A, 0x48}
Raw Request >>> {0x01, 0x03, 0x00, 0x06, 0x00, 0x02, 0x24, 0x0A}
Raw Response (9 bytes) <<< {0x01, 0x03, 0x04, 0x41, 0x87, 0xDD, 0x10, 0x06, 0xBA}
Raw Request >>> {0x01, 0x03, 0x00, 0x02, 0x00, 0x02, 0x65, 0xCB}
Raw Response (9 bytes) <<< {0x01, 0x03, 0x04, 0x3A, 0x65, 0x8F, 0x94, 0x83, 0x6B}
Raw Request >>> {0x01, 0x03, 0x00, 0x06, 0x00, 0x02, 0x24, 0x0A}
Raw Response (9 bytes) <<< {0x01, 0x03, 0x04, 0x41, 0x87, 0xDD, 0x10, 0x06, 0xBA}
Raw Request >>> {0x01, 0x03, 0x00, 0x02, 0x00, 0x02, 0x65, 0xCB}
Raw Response (9 bytes) <<< {0x01, 0x03, 0x04, 0x3A, 0x66, 0x89, 0xA7, 0x30, 0xDE}
Raw Request >>> {0x01, 0x03, 0x00, 0x06, 0x00, 0x02, 0x24, 0x0A}
Raw Response (9 bytes) <<< {0x01, 0x03, 0x04, 0x41, 0x88, 0x03, 0xB0, 0x6F, 0x61}
Successfully connected to SD Card with card/slave select on pin 12
Successfully connected to SD Card with card/slave select on pin 12
Data Logger: nh07k
Data Logger File: nh07k_2019-05-10.csv
Sampling Feature UUID: b918f150-4fff-424d-813a-a69a808a93b6,
"Sensor Name:","EnviroDIY Mayfly","EnviroDIY Mayfly","ExternalVoltage","ExternalVoltage","KellerNanolevel","KellerNanolevel","MaximDS3231"
"Variable Name:","sequenceNumber","batteryVoltage","voltage","voltage","temperature","gaugeHeight","temperatureDatalogger"
"Result Unit:","Dimensionless","volt","volt","volt","degreeCelsius","meter","degreeCelsius"
"Result UUID:","0cf94fc8-a5d2-4fbe-82f2-2a81650575a8","2c58e64d-6b66-4d9e-b893-bfdb10b65426","9e47e1aa-2ef6-4283-9a25-537cfd78b17b","ebddd4d7-562d-481b-8356-d1f464fc5685","7bc30855-ae08-4865-ab89-a8e17df93bfc","f40a9dff-2c54-43ae-a016-1c5095c188eb","3907922a-56fe-46f3-a56e-9de6b77d3679"
"Date and Time in UTC-8","SampNum","Battery","extVoltage","extVoltage","kellerNanoTemp","kellerNanoHeight","BoardTemp"

 \/---- Line Saved to SD Card ----\/
2019-05-10 11:35:00,1,4.548,0.7973,0.0075,16.99,0.0090,20.50


  Modem setup up 1st pass

modemWakeFxnL
Get IP number
mdmIP:0.0.0.0
mdmIP:0.0.0.0
mdmIP:0.0.0.0
mdmIP:192.168.42.78
  Connecting to the Internet...

  sending..


Sending data to data.envirodiy.org
-- Response Code --
201
SyncTimeCheck 1557488100remainder 2100 check+-2048
  atl..Running a NIST clock sync. NeedSync 1
Attempting to synchronize RTC with NIST
This may take up to two minutes!
Clock already within 5 seconds of time.
modemSleepFxnH
  Disconnecting from the Internet...

modemSleepFxnH
---Complete-------------------------------
```

For Feather M4 express test:

```text
---Boot. Build date:May 10 2019 12:07:23src\atlMayfly.cpp rel1_dvlp1m
FeatherM4 r1 Ram available:189711

Good BatV=4.14
Using ModularSensors Library version 0.21.4
Successfully connected to SD Card with card/slave select on pin 10
COMMON LoggerId Set: aut01a1
COMMON Logging Interval(min): 5
COMMON LiIon Type: 1
COMMON Set TimeZone ; -8
COMMON tbd GEOGRAPHICAL_ID to "LCC45a1-190328_2047"
NETWORK WiFiId: was 'xxxx' now 'AzondeNetSsid'
PROVIDER Setting registration token: 38486242-cd9f-42f5-ad17-79b480cf2d28
PROVIDER Setting SamplingFeature: cb344d37-b557-400d-b999-f9b125cade29
0:SampleNumber_UUID={b6500c40-6339-47c9-ba65-5f717550432f} match  & added.
1:Batt_UUID={0f9c6292-3646-4ab6-8aa3-ca542d5eee49} match  & added.
Parse ini;  ms_cfg.ini
Error on line : 33
Logger timezone is set to UTC -8
RTC timezone is set to UTC
Start Time: 2019-05-10T12:40:07-08:00 TZ=-8
 Ram available:189711
A modem has been tied to this logger!
---NewReading-----------------------------
Successfully connected to SD Card with card/slave select on pin 10

 \/---- Line Saved to SD Card ----\/
2019-05-10 12:40:11,1,4.144


modemWakeFxn!Get IP number
mdmIP:192.168.42.72

Sending data to data.envirodiy.org
-- Response Code --
201
Attempting to synchronize RTC with NIST
This may take up to two minutes!
Clock already within 5 seconds of time.
modemSleepFxn!
---Complete-------------------------------

---NewReading-----------------------------
Successfully connected to SD Card with card/slave select on pin 10

 \/---- Line Saved to SD Card ----\/
2019-05-10 12:40:32,2,4.183


modemWakeFxn!
Sending data to data
```
