# Rule Set Developed 08/2018
The following chart outlines the various code numbers and associated rules used by the StationXML-Validator.
Also included are the filenames for test cases that correspond to a specific rule. 

| Error Code | Rule Description          | Restrictions | Test Case Fail | Test Case Pass |
|:----:|----------------|---------|:---------:|:---------:|
|      | **Network Level Validation**     ||||
|      | **`Network Definition Errors`** ||||
| 101  | Network:Code must be assigned a string consisting of 1-2 uppercase characters A-Z and or numeric characters 0-9. ||||
||||||
|      | **`Network Time Errors`** ||||
| 110  | Network:startDate is required. ||||
| 111  | Network:startDate must occur before Network:endDate if Network:endDate is available. ||||
| 112  | Network:Epoch must encompass all subordinate Station:Epoch [Epoch=startDate-endDate]. ||||
||||||
|      | **Station Level Validation** ||||
|      | **`Station Definition Errors`** ||||
| 201  | Station:Code must be assigned a string consisting of 1-5 uppercase characters A-Z and or numeric characters 0-9. ||||
||||||
|      | **`Station Time Errors`** ||||
| 210  | Station:startDate is required. ||||
| 211  | Station:startDate must occur before Station:endDate if Station:endDate is available. ||||
| 212  | Station:Epoch must encompass all subordinate Channel:Epoch [Epoch=startDate-endDate]. ||||
| 213  | Station:CreationDate is required. ||||
||||||
|      | **`Station Position Errors`** ||||
| 220  | Station:Latitude must be assigned a value that is not 0 and between -90 and 90. ||[F1_220](https://service.iris.edu/fdsnws/station/1/query?net=NC&sta=IRGMT&starttime=2005-08-20T20:00:00&level=response&format=xml&includecomments=true&nodata=404)||
| 221  | Station:Longitude must be assigned a value that is not 0 and between -180 and 180. ||[F1_221](https://service.iris.edu/fdsnws/station/1/query?net=NC&sta=IRGMT&starttime=2005-08-20T20:00:00&level=response&format=xml&includecomments=true&nodata=404)||
| 222  | Station:Position must be within 1 km of all subordinate Channel:Position. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|[F1_222](https://service.iris.edu/fdsnws/station/1/query?net=AV&sta=CETU&cha=EHZ&starttime=2009-08-20T20:00:00&level=response&format=xml&includecomments=true&nodata=404)||
| 223  | Station:Elevation must be within 1 km of all subordinate Channel:Elevation. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|[F1_223](https://service.iris.edu/fdsnws/station/1/query?net=ER&sta=HOO&cha=EHZ&starttime=2009-08-20T20:00:00&level=response&format=xml&includecomments=true&nodata=404)|
||||||
|      | **Channel level validation** ||||
|      | **`Channel Definition Errors`** ||||
| 301  | Channel:Code must be assigned a string consisting of 1-3 uppercase characters A-Z and or numeric characters 0-9. ||||
| 302  | Channel:locationCode must be unassigned or be assigned a string consisting of 1-3 uppercase characters A-Z and or numeric characters 0-9.||||
| 303  | CalibrationUnits:Name is not defined in [Unit name overview for IRIS StationXML validator](https://github.com/iris-edu/StationXML-Validator/wiki/Unit-name-overview-for-IRIS-StationXML-validator). ||||
| 304  | Channel:Sensor:Description cannot be null. ||||
| 305  | If Channel:SampleRate equals 0 then Response information should not be included. ||||
||||||
|      | **`Channel Time Errors`** ||||
| 310  | Channel:startDate is required. ||||
| 311  | Channel:startDate must occur before Channel:endDate if Channel:endDate is available. ||||
||||||
|      | **`Channel Position Errors`** ||||
| 320  | Channel:Latitude must be assigned a value that is not 0 and between -90 and 90. ||||
| 321  | Channel:Longitude must be assigned a value that is not 0 and between -180 and 180. ||||
| 322  | Channel:Depth must be assigned a value. ||||
||||||
|      | **`Channel Orientation Errors`** ||||
| 330  | Azimuth must be assigned a value between 0 and 360. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|||
| 331  | Dip must be assigned a value between -90 and 90. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|||
| 332  | Channel:Azimuth and or Channel:Dip do not correspond, within 5 degrees of tolerance, to last digit of [orthogonal Channel:Code](https://github.com/iris-edu/StationXML-Validator/wiki/Channel:Code-Orthogonal-Orientation-Guidelines#orthogonal-orientations). |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|||
||||||
|      | **Response Level Validation** |
|      | **`Response Stage Errors`** ||||
| 401  | Stage:number must start at 1 and be sequential. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|[F1_401](https://service.iris.edu/fdsnws/station/1/query?net=GB&sta=CWF&cha=BHE&starttime=2005-08-20T20:00:00&level=response&format=xml&includecomments=true&nodata=404)||
| 402  | Stage[N]:InputUnits:Name and/or  Stage[N]:OutputUnits:Name are not defined in [Unit name overview for IRIS StationXML validator](https://github.com/iris-edu/StationXML-Validator/wiki/Unit-name-overview-for-IRIS-StationXML-validator).|[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|||
| 403  | Stage[N]:InputUnits:Name must equal Stage[N-1]:OutputUnits:Name. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|||
| 404  | Stage types FIR, Coefficient, or PolesZeros with transfer function type Digital must include Decimation and StageGain elements. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|||
| 405  | Stage of type ResponseList cannot be the only stage available in a response. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|||
||||||
|      | **`Response InstrumentSensitivity and StageGain Errors`** ||||
| 410  | InstrumentSensitivity:Value cannot be unassigned or assigned 0 or Null. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|[F1_410](https://service.iris.edu/fdsnws/station/1/query?net=GE&sta=LVC&loc=10&cha=HHE&starttime=2018-01-01T01:00:00&level=response&format=xml&includecomments=true&nodata=404), [F2_410](https://service.iris.edu/fdsnws/station/1/query?net=II&sta=BFO&loc=00&cha=LA1&starttime=2018-01-01T00:00:00&level=response&format=xml&includecomments=true&nodata=404)||
| 411  | InstrumentSensitivity:Frequency must be less than Channel:SampleRate/2 [Nyquist Frequency]. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|||
| 412  | InstrumentSensitivity:Value must equal the product of all StageGain:Value if all StageGain:Frequency are equal to InstrumentSensitivity:Frequency [Normalization Frequency]. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|||
| 413  | StageGain:Value cannot be assigned 0 or Null. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|||
| 414  | If Stage[N] of type PolesZeros contains a Zero where both Real and Imaginary components equal 0 then InstrumentSensitivity:Frequency cannot equal 0 and Stage[N]:StageGain:Frequency cannot equal 0. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|[F1_414](https://service.iris.edu/fdsnws/station/1/query?net=UW&sta=LON&cha=BHE&starttime=1992-06-01T00:00:10&endtime=1992-06-10T00:00:10&level=response&format=xml&includecomments=true&nodata=404), [F2_414](https://service.iris.edu/fdsnws/station/1/query?net=IU&sta=ANMO&cha=EHE&starttime=1994-04-27T07:30:00&level=response&format=xml&includecomments=true&nodata=404)||
||||||
|      | **`Response Decimation Errors`** ||||
| 420  | A Response must contain at least one instance of Response:Stage:Decimation. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|||
| 421  | Stage[Final]:Decimation:InputSampleRate divided by Stage[Final]:Decimation:Factor must equal Channel:SampleRate. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|||
| 422  | Stage[N]:Decimation:InputSampleRate must equal Stage[N-1]:Decimation:InputSampleRate divided by Stage[N-1]:Decimation:Factor. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|||
||||||
