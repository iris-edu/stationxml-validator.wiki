| Code | Rule           | Test file |
|:----:|----------------|:---------:|
|      | **Network level validation** | |
| 101  | Network code not null | 101_netcode_notnull.xml |
| 102  | Network code too long, empty string, or invalid characters | 102_netcode_length.xml |
| 103  | Network starttime required | 103_netstarttime.xml |
| 105  | Network startDate < endDate when endDate available | 105_netstart_after_netend.xml |
| 152  | station epoch overlap is not allowed | 152_staepoch_overlap.xml |
|      | **Station level validation** |  |
| 201  | Station code not null | 201_stacode_notnull.xml |
| 202  | Station code too long, empty string, or wrong characters | 202_stacode_length.xml |
| 203  | Station startDate required | 203_stastarttime.xml |
| 205  | Station startDate < endDate when endDate is available | 205_stastart_after_staend.xml |
| 206  | Station latitude invalid | 206_stalat.xml |
| 207  | Station longitude invalid | 207_stalon.xml |
| 209  | Station creation time must exist | 209_stacreationtime.xml |
| 210  | Station elevation must be equal to or above Channel elevation | 210_staelev_above_chaelev.xml |
| 251  | Distance from station to channel must not exceed 1 km | 251_stacha_distance.xml |
| 252  | Channel epoch overlap not allowed | 252_chaepoch_overlap.xml |
|      | **Channel level validation** |  |
| 301  | Channel code must exist | 301_chacode_notnull.xml |
| 302  | Channel code too long, empty string, or invalid characters | 302_chacode_length.xml |
| 303  | Channel startDate is required | 303_chastarttime.xml |
| 305  | Channel startDate < endDate when endDate available | 305_chastart_after_chaend.xml |
| 306  | Channel latitude is invalid | 306_chalat.xml |
| 307  | Channel longitude is invalid | 307_chalon.xml |
| 308  | Channel depth is required | 308_chadepth_notnull.xml |
| 309  | Channel azimuth is invalid | 309_chaaz_outofrange.xml |
| 310  | Channel sensor cannot be null | 310_chasensor_notnull.xml |
| 311  | Channel sensor description cannot be null/empty | 311_chasensordescription_notnull.xml |
| 312  | Calibration unit is invalid | 312_invalid_calibrationunit.xml |
|      | **Response level validation** |  |
| 401  | The 'number' attribute of Response::Stage element must start at 1 and be sequential     |           |
| 402  | The element <InputUnits> of a stage must match the element <OutputUnits> of the preceding stage, except for stages 0 or 1.     |           |
| 403  | The element StageGain::Value or InstrumentSensitivity::Value must be non-zero.     |           |
| 405  | If Channel sample rate = 0, no Response should be included.     |           |
| 406  | If Channel sample rate > 0, at least one stage must be included and be comprised of units, gain, and sample rate.     |           |
| 407  | If Channel sample rate > 0, total instrument response must exist as either <InstrumentSensitivity> or <InstrumentResponse>.     |           |
| 408  | The value of Channel::SampleRate must be equal to the value of Decimation::InputSampleRate divided by Decimation::Factor of the final response stage.     |           |
| 409  | Response stages having Coefficient, FIR ResponseList or a PolesZeros with with transfer function type Digital, must include a Decimation element.     |           |
| 410  | Any FIR instrument type must include coefficient elements.     |           |
| 411  | InputUnits for Stage-Sensitivity must come from approved list of unit names.     |           |
| 412  | OutputUnits for Stage-Sensitivity must come from approved list of unit names.     |           |
| 413  | If the value of Stage::Decimation::Factor is > 1 then Stage::Decimation::Correction must be non-zero.     |           |
| 511  | Input Units for Stage::Filter must come from approved list of unit names.     |           |
| 512  | OutputUnits for Stage::Filter must come from approved list of unit names.     |           |