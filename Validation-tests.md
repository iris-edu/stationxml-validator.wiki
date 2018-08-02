# Rule Set Developed 08/2018
The following chart outlines the various code numbers and associated rules used by the StationXML-Validator.
Also included are the filenames for test cases that correspond to a specific rule. 

| Error Code | Rule Description          | Restrictions | Test Case Pass | Test Case Fail |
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
| 220  | Station:Latitude must be assigned a value that is not 0 and between -90 and 90. ||||
| 221  | Station:Longitude must be assigned a value that is not 0 and between -180 and 180. ||||
| 222  | Station:Position must be within 1 km of all subordinate Channel:Position. ||||
| 223  | Station:Elevation must be within 1 km of all subordinate Channel:Elevation. ||||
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
| 330  | Azimuth must be assigned a value between 0 and 360. ||||
| 331  | Dip must be assigned a value between -90 and 90. ||||
| 332  | Channel:Azimuth and or Channel:Dip do not correspond, within 5 degrees of tolerance, to last digit of orthogonal Channel:Code.<br/>Z — Dip -90, Azimuth 0 degrees (Reversed: Dip 90, Azimuth 0 degrees).<br/>N — Dip 0, Azimuth 0 degrees (Reversed: Dip 0, Azimuth 180 degrees).<br/>E — Dip 0, Azimuth 90 degrees (Reversed: Dip 0, Azimuth 270 degrees).<br/>If these convention are not true, assign last digit of Channel:Code as 1, 2, 3. ||||
||||||
|      | **Response Level Validation** |
|      | **`Response Stage Errors`** ||||
| 401  | Stage:number must start at 1 and be sequential. ||||
| 402  | Stage[N]:InputUnits:Name and/or  Stage[N]:OutputUnits:Name are not defined in [Unit name overview for IRIS StationXML validator](https://github.com/iris-edu/StationXML-Validator/wiki/Unit-name-overview-for-IRIS-StationXML-validator).||||
| 403  | Stage[N]:InputUnits:Name must equal Stage[N-1]:OutputUnits:Name. ||||
| 404  | Stage types FIR, Coefficient, or PolesZeros with transfer function type Digital must include Decimation and StageGain elements. ||||
| 405  | Stage of type ResponseList cannot be the only stage available in a response. ||||
||||||
|      | **`Response InstrumentSensitivity and StageGain Errors`** ||||
| 410  | InstrumentSensitivity:Value cannot be assigned 0 or Null. ||||
| 411  | InstrumentSensitivity:Frequency must be less than Channel:SampleRate/2 [Nyquist Frequency]. ||||
| 412  | InstrumentSensitivity:Value must equal the product of all StageGain:Value if all StageGain:Frequency are equal to InstrumentSensitivity:Frequency [Normalization Frequency]. ||||
| 413  | StageGain:Value cannot be assigned 0 or Null. ||||
| 414  | If Stage[N] of type PolesZeros contains a Zero where both Real and Imaginary components equal 0 then InstrumentSensitivity:Frequency cannot equal 0 and Stage[N]:StageGain:Frequency cannot equal 0. ||||
||||||
|      | **`Response Decimation Errors`** ||||
| 420  | A Response must contain at least one instance of Response:Stage:Decimation. ||||
| 421  | Stage[Final]:Decimation:InputSampleRate divided by Stage[Final]:Decimation:Factor must equal Channel:SampleRate. ||||
| 422  | Stage[N]:Decimation:InputSampleRate must equal Stage[N-1]:Decimation:InputSampleRate divided by Stage[N-1]:Decimation:Factor. ||||
||||||




# Original Rule Set

The following chart outlines the various code numbers and associated rules used by the StationXML-Validator.

Also included are the filenames for test cases that correspond to a specific rule. 

| Error Code | Rule Description          |
|:----:|----------------|
|      | **Network level validation** |
| 101  | Network attribute 'code' cannot be null |
| 102  | Network attribute 'code' must consist of a two-character string |
| 103  | Network element 'startDate' is required |
| 105  | Network element 'startDate' must occur before Network element 'endDate', if 'endDate' is available |
| 152  | Station epochs cannot overlap in time |
|      | **Station level validation** |
| 201  | Station attribute 'code' cannot be null |
| 202  | Station code too long, empty string, or wrong characters |
| 203  | Station startDate required |
| 205  | Station startDate < endDate when endDate is available |
| 206  | Station latitude invalid |
| 207  | Station longitude invalid |
| 209  | Station creation time must exist |
| 210  | Station elevation must be equal to or above Channel elevation |
| 251  | Distance from station to channel must not exceed 1 km |
| 252  | Channel epoch overlap not allowed |
|      | **Channel level validation** |
| 301  | Channel attribute 'code' cannot be null, must match [A-Za-z0-9\\*\\?]{1,3} |
| 302  | Channel attribute 'location' cannot be null, must match ([A-Za-z0-9\\*\\?\\-\\ ]{1,2})?
| 303  | Channel startDate is required |
| 305  | Channel startDate < endDate when endDate available |
| 306  | Channel latitude is invalid |
| 307  | Channel longitude is invalid |
| 308  | Channel depth is required |
| 309  | Channel azimuth is invalid |
| 310  | If Channel sample rate = 0, no Response should be included|
| 311  | Channel sensor description cannot be null/empty |
| 312  | Calibration unit is invalid |
| 314  | Invalid Dip value |
| 315  | Invalid channel orientation |
|      | **Response level validation** |
| 401  | The 'number' attribute of Response::Stage element must start at 1 and be sequential |
| 402  | The element <InputUnits> of a stage must match the element <OutputUnits> of the preceding stage, except for stages 0 or 1. |
| 403  | The element StageGain::Value or InstrumentSensitivity::Value must be non-zero. |
| 405  | If Channel sample rate = 0, no Response should be included. |
| 406  | If Channel sample rate > 0, at least one stage must be included and be comprised of units, gain, and sample rate.     |
| 407  | If Channel sample rate > 0, total instrument response must exist as either <InstrumentSensitivity> or <InstrumentResponse>. |
| 408  | The value of Channel::SampleRate must be equal to the value of Decimation::InputSampleRate divided by Decimation::Factor of the final response stage. |
| 409  | Response stages having Coefficient, FIR ResponseList or a PolesZeros with with transfer function type Digital, must include a Decimation element. |
| 410  | Any FIR instrument type must include coefficient elements. |
| 411  | InputUnits for Stage-Sensitivity must come from approved list of unit names. |
| 412  | OutputUnits for Stage-Sensitivity must come from approved list of unit names. |
| 413  | If the value of Stage::Decimation::Factor is > 1 then Stage::Decimation::Correction must be non-zero. |
| 511  | Input Units for Stage::Filter must come from approved list of unit names. |
| 512  | OutputUnits for Stage::Filter must come from approved list of unit names. |