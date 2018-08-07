# Rule Set Developed 08/2018
The following chart outlines the various code numbers and associated rules used by the StationXML-Validator.
Also included are the filenames for test cases that correspond to a specific rule. 

| Error Code | Rule Description          | Restrictions | Test Case Fail | Test Case Pass |
|:----:|----------------|------|:---------:|:---------:|
|      | **Network Level Validation**     ||||
|      | **`Network Definition Errors`** ||||
| 101  | Network:Code must be assigned a string consisting of 1-2 uppercase characters A-Z and or numeric characters 0-9. ||[F1_101](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Network_100/F1_101.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
||||||
|      | **`Network Time Errors`** ||||
| 110  | Network:startDate is required. ||[F1_110](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Network_100/F1_110.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 111  | Network:startDate must occur before Network:endDate if Network:endDate is available. ||[F1_111](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Network_100/F1_111.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 112  | Network:Epoch must encompass all subordinate Station:Epoch [Epoch=startDate-endDate]. ||[F1_112](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Network_100/F1_112.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
||||||
|      | **Station Level Validation** ||||
|      | **`Station Definition Errors`** ||||
| 201  | Station:Code must be assigned a string consisting of 1-5 uppercase characters A-Z and or numeric characters 0-9. ||[F1_201](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Station_200/F1_201.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
||||||
|      | **`Station Time Errors`** ||||
| 210  | Station:startDate is required. ||[F1_210](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Station_200/F1_210.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 211  | Station:startDate must occur before Station:endDate if Station:endDate is available. ||[F1_211](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Station_200/F1_211.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 212  | Station:Epoch must encompass all subordinate Channel:Epoch [Epoch=startDate-endDate]. ||[F1_212](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Station_200/F1_212.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 213  | Station:CreationDate is required. ||[F1_213](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Station_200/F1_213.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
||||||
|      | **`Station Position Errors`** ||||
| 220  | Station:Latitude must be assigned a value that is not 0 and between -90 and 90. ||[F1_220](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Station_200/F1_220.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 221  | Station:Longitude must be assigned a value that is not 0 and between -180 and 180. ||[F1_221](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Station_200/F1_221.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 222  | Station:Position must be within 1 km of all subordinate Channel:Position. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|[F1_222](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Station_200/F1_222.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 223  | Station:Elevation must be within 1 km of all subordinate Channel:Elevation. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|[F1_223](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Station_200/F1_223.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
||||||
|      | **Channel level validation** ||||
|      | **`Channel Definition Errors`** ||||
| 301  | Channel:Code must be assigned a string consisting of 1-3 uppercase characters A-Z and or numeric characters 0-9. |||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 302  | Channel:locationCode must be unassigned or be assigned a string consisting of 1-3 uppercase characters A-Z and or numeric characters 0-9.|||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 303  | CalibrationUnits:Name is not defined in [Unit name overview for IRIS StationXML validator](https://github.com/iris-edu/StationXML-Validator/wiki/Unit-name-overview-for-IRIS-StationXML-validator). ||[F1_303](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Channel_300/F1_303)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 304  | Channel:Sensor:Description cannot be null. |||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 305  | If Channel:SampleRate equals 0 then Response information should not be included. |||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
||||||
|      | **`Channel Time Errors`** ||||
| 310  | Channel:startDate is required. |||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 311  | Channel:startDate must occur before Channel:endDate if Channel:endDate is available. |||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
||||||
|      | **`Channel Position Errors`** ||||
| 320  | Channel:Latitude must be assigned a value that is not 0 and between -90 and 90. ||[F1_320](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Channel_300/F1_320.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 321  | Channel:Longitude must be assigned a value that is not 0 and between -180 and 180. ||[F1_321](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Channel_300/F1_321.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 322  | Channel:Depth must be assigned a value. |||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
||||||
|      | **`Channel Orientation Errors`** ||||
| 330  | Azimuth must be assigned a value between 0 and 360. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|[F1_330](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Channel_300/F1_330.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 331  | Dip must be assigned a value between -90 and 90. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 332  | Channel:Azimuth and or Channel:Dip do not correspond, within 5 degrees of tolerance, to last digit of [orthogonal Channel:Code](https://github.com/iris-edu/StationXML-Validator/wiki/Channel:Code-Orthogonal-Orientation-Guidelines#orthogonal-orientations). |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
||||||
|      | **Response Level Validation** |
|      | **`Response Stage Errors`** ||||
| 401  | Stage:number must start at 1 and be sequential. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|[F1_401](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Response_400/F1_401.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 402  | Stage[N]:InputUnits:Name and/or  Stage[N]:OutputUnits:Name are not defined in [Unit name overview for IRIS StationXML validator](https://github.com/iris-edu/StationXML-Validator/wiki/Unit-name-overview-for-IRIS-StationXML-validator).|[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 403  | Stage[N]:InputUnits:Name must equal Stage[N-1]:OutputUnits:Name. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 404  | Stage types FIR, Coefficient, or PolesZeros with transfer function type Digital must include Decimation and StageGain elements. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 405  | Stage of type ResponseList cannot be the only stage available in a response. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
||||||
|      | **`Response InstrumentSensitivity and StageGain Errors`** ||||
| 410  | InstrumentSensitivity:Value cannot be unassigned or assigned 0 or Null. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel), [R1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#response)|[F1_410](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Response_400/F1_410.xml), [F2_410](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Response_400/F2_410.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 411  | InstrumentSensitivity:Frequency must be less than Channel:SampleRate/2 [Nyquist Frequency]. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel), [R1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#response)||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 412  | InstrumentSensitivity:Value must equal the product of all StageGain:Value if all StageGain:Frequency are equal to InstrumentSensitivity:Frequency [Normalization Frequency]. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel), [R1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#response)||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 413  | StageGain:Value cannot be assigned 0 or Null. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel), [R1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#response)||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 414  | If Stage[N] of type PolesZeros contains a Zero where both Real and Imaginary components equal 0 then InstrumentSensitivity:Frequency cannot equal 0 and Stage[N]:StageGain:Frequency cannot equal 0. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)|[F1_414](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Response_400/F1_414.xml), [F2_414](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Response_400/F2_414.xml)|[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
||||||
|      | **`Response Decimation Errors`** ||||
| 420  | A Response must contain at least one instance of Response:Stage:Decimation. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 421  | Stage[Final]:Decimation:InputSampleRate divided by Stage[Final]:Decimation:Factor must equal Channel:SampleRate. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
| 422  | Stage[N]:Decimation:InputSampleRate must equal Stage[N-1]:Decimation:InputSampleRate divided by Stage[N-1]:Decimation:Factor. |[C1](https://github.com/iris-edu/StationXML-Validator/wiki/Restrictions#channel)||[PASS](https://github.com/iris-edu/StationXML-Validator/blob/master/Validator_TestSuite/Pass/Validator_Pass.xml)|
||||||
