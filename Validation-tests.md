#### NETWORK level validation rules

101 -- Network code not null

102 -- Network code too long, empty string, or invalid characters

103 -- Network starttime required

105 -- Network startDate < endDate when endDate available

152 -- station epoch overlap is not allowed

#### STATION level validation rules

201 -- Station code not null

202 -- Station code too long, empty string, or wrong characters

203 -- Station startDate required

205 -- Station startDate < endDate when endDate is available

206 -- Station latitude invalid

207 -- Station longitude invalid

209 -- Station creation time must exist

210 -- Station elevation must be equal to or above Channel elevation

251 -- Distance from station to channel must not exceed 1 km

252 -- Channel epoch overlap not allowed

#### CHANNEL level validation rules

301 -- Channel code must exist

302 -- Channel code too long, empty string, or invalid characters

303 -- Channel startDate is required

305 -- Channel startDate < endDate when endDate available

306 -- Channel latitude is invalid

307 -- Channel longitude is invalid

308 -- Channel depth is required

309 -- Channel azimuth is invalid

310 -- Channel sensor cannot be null

311 -- Channel sensor description cannot be null/empty

312 -- Calibration unit is invalid

#### RESPONSE level validation rules
The following rules are considered for StationXML files which include a <Response> element (not to include LOG files)

401 -- The 'number' attribute of Response::Stage element must start at 1 and be sequential

402 -- The element <InputUnits> of a stage must match the element <OutputUnits> of the preceding stage, except for stages 0 or 1.

403 -- The element StageGain::Value or InstrumentSensitivity::Value must be non-zero.

405 -- If Channel sample rate = 0, no Response should be included.

406 -- If Channel sample rate > 0, at least one stage must be included and be comprised of units, gain, and sample rate.

407 -- If Channel sample rate > 0, total instrument response must exist as either <InstrumentSensitivity> or <InstrumentResponse>.

408 -- The value of Channel::SampleRate must be equal to the value of Decimation::InputSampleRate divided by Decimation::Factor of the final response stage.

409 -- Response stages having Coefficient, FIR ResponseList or a PolesZeros with with transfer function type Digital, must include a Decimation element.

410 -- Any FIR instrument type must include coefficient elements.

411 -- InputUnits for Stage-Sensitivity must come from approved list of unit names.

412 -- OutputUnits for Stage-Sensitivity must come from approved list of unit names.

413 -- If the value of Stage::Decimation::Factor is > 1 then Stage::Decimation::Correction must be non-zero.

511 -- Input Units for Stage::Filter must come from approved list of unit names.

512 -- OutputUnits for Stage::Filter must come from approved list of unit names.

| Code | Rule           | Test file |
|:----:|----------------|:---------:|
|      | **Network level validation**        |           |
| 101  | logusage       |    N/A    |
| 102  | timeseries     |           |
| 103  | resp           |           |
| 105  | evalresp       |           |
| 152  | icab           |           |
|      | **Station level validation         |           |
| 201  | traveltime     |           |
| 202  | flinnengdahl   |           |
| 203  | virtualnetwork |           |
| 205  | sacpz          |           |
| 206  | restricted     |           |
| 207  | fedcatalog     |           |
| 209  | metadatachange |           |
| 210  | event          |           |
| 251 | dataselect     |           |
| 251 | dataselect     |           |
| 251 | dataselect     |           |
| 251 | dataselect     |           |
| 251 | dataselect     |           |
| 251 | dataselect     |           |
| 251 | dataselect     |           |
| 251 | dataselect     |           |
| 251 | dataselect     |           |
| 251 | dataselect     |           |
| 251 | dataselect     |           |
| 251 | dataselect     |           |
| 251 | dataselect     |           |
| 251 | dataselect     |           |