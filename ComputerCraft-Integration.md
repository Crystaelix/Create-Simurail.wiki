| Peripheral                     | Type Name                 |
| -                              | -                         |
| [Physics Bogie](#pb)           | Simurail_PhysicsBogey     |
| [Bogie Probe Reader](#pr)      | Simurail_ProbeReader      |
| [Bogie Remote Controller](#rc) | Simurail_RemoteController |
| [Track Switch](#ts)            | Simurail_ProbeReader      |

# Physics Bogie<a name="pb"></a>

## Functions

| Name                                                                           | Description                                                   |
| -                                                                              | -                                                             |
| [isPhysicsEnabled](#pb_isPhysicsEnabled)                                       | Gets whether physics behavior is enabled.                     |
| [setPhysicsEnabled](#pb_setPhysicsEnabled)                                     | Sets whether physics behavior is enabled.                     |
| [allowsYawOffset](#pb_allowsYawOffset)                                         | Gets whether yaw offset is allowed.                           |
| [setAllowYawOffset](#pb_setAllowYawOffset)                                     | Sets whether yaw offset is allowed.                           |
| [allowsPitchOffset](#pb_allowsPitchOffset)                                     | Gets whether pitch offset is allowed.                         |
| [setAllowPitchOffset](#pb_setAllowPitchOffset)                                 | Sets whether pitch offset is allowed.                         |
| [allowsVerticalOffset](#pb_allowsVerticalOffset)                               | Gets whether vertical offset is allowed.                      |
| [setAllowVerticalOffset](#pb_setAllowVerticalOffset)                           | Sets whether vertical offset is allowed.                      |
| [allowsLateralOffset](#pb_allowsLateralOffset)                                 | Gets whether lateral offset is allowed.                       |
| [setAllowLateralOffset](#pb_setAllowLateralOffset)                             | Sets whether lateral offset is allowed.                       |
| [allowsVerticalMovement](#pb_allowsVerticalMovement)                           | Gets whether vertical movement is allowed.                    |
| [setAllowVerticalMovement](#pb_setAllowVerticalMovement)                       | Sets whether vertical movement is allowed.                    |
| [getAxleOffset](#pb_getAxleOffset)                                             | Gets the vertical axle offset.                                |
| [setAxleOffset](#pb_setAxleOffset)                                             | Sets the vertical axle offset.                                |
| [getMaxStress](#pb_getMaxStress)                                               | Gets the maximum stress impact.                               |
| [setMaxStress](#pb_setMaxStress)                                               | Sets the maximum stress impact.                               |
| [getTiltStrength](#pb_getTiltStrength)                                         | Gets the tilt strength.                                       |
| [setTiltStrength](#pb_setTiltStrength)                                         | Sets the tilt strength.                                       |
| [getProbeDistance](#pb_getProbeDistance)                                       | Gets the probe distance.                                      |
| [setProbeDistance](#pb_setProbeDistance)                                       | Sets the probe distance.                                      |
| [getControlMode](#pb_getControlMode)                                           | Gets the redstone control mode.                               |
| [setControlMode](#pb_setControlMode)                                           | Sets the redstone control mode.                               |
| [getBrakeStrength](#pb_getBrakeStrength)                                       | Gets the brake strength.                                      |
| [getGroupBrakeStrength](#pb_getGroupBrakeStrength)                             | Gets the brake strength of the bogie group.                   |
| [hasBrakeStrengthOverride](#pb_hasBrakeStrengthOverride)                       | Gets whether a brake strength override is set.                |
| [setBrakeStrengthOverride](#pb_setBrakeStrengthOverride)                       | Sets the brake strength override.                             |
| [disableBrakeStrengthOverride](#pb_disableBrakeStrengthOverride)               | Disables the brake strength override.                         |
| [getSteerValue](#pb_getSteerValue)                                             | Gets the steer value.                                         |
| [getGroupSteerValue](#pb_getGroupSteerValue)                                   | Gets the steer value of the bogie group.                      |
| [hasSteerValueOverride](#pb_hasSteerValueOverride)                             | Gets whether a steer value override is set.                   |
| [setSteerValueOverride](#pb_setSteerValueOverride)                             | Sets the steer value override.                                |
| [disableSteerValueOverride](#pb_disableSteerValueOverride)                     | Disables the steer value override.                            |
| [getStressMultiplier](#pb_getStressMultiplier)                                 | Gets the stress multiplier.                                   |
| [hasStressMultiplierOverride](#pb_hasStressMultiplierOverride)                 | Gets whether a stress multiplier override is set.             |
| [setStressMultiplierOverride](#pb_setStressMultiplierOverride)                 | Sets the stress multiplier override.                          |
| [disableStressMultiplierOverride](#pb_disableStressMultiplierOverride)         | Disables the stress multiplier override.                      |
| [hasTrack](#pb_hasTrack)                                                       | Gets whether a track is present.                              |
| [isDerailed](#pb_isDerailed)                                                   | Gets whether a track is absent.                               |
| [getLateralCurvature](#pb_getLateralCurvature)                                 | Gets the unsigned lateral curvature of the track.             |
| [getVerticalCurvature](#pb_getVerticalCurvature)                               | Gets the signed vertical curvature of the track.              |
| [getTrackPos](#pb_getTrackPos)                                                 | Gets the track position.                                      |
| [getTrackDir](#pb_getTrackDir)                                                 | Gets the track direction.                                     |
| [getTrackVert](#pb_getTrackVert)                                               | Gets the track normal.                                        |
| [getProbeData](#pb_getProbeData)                                               | Gets the complete probe data.                                 |
| [getProbeStationDistance](#pb_getProbeStationDistance)                         | Gets the probed station distance.                             |
| [getProbeStationName](#pb_getProbeStationName)                                 | Gets the probed station name.                                 |
| [getProbeStationId](#pb_getProbeStationId)                                     | Gets the probed station UUID.                                 |
| [getProbeStationPos](#pb_getProbeStationPos)                                   | Gets the probed station track position.                       |
| [getProbeStationBlockPos](#pb_getProbeStationBlockPos)                         | Gets the probed station block position.                       |
| [getProbeStationPowered](#pb_getProbeStationPowered)                           | Gets whether the probed station is powered.                   |
| [getProbeSignalDistance](#pb_getProbeSignalDistance)                           | Gets the probed signal distance.                              |
| [getProbeSignalNames](#pb_getProbeSignalNames)                                 | Gets the probed signal names.                                 |
| [getProbeSignalPos](#pb_getProbeSignalPos)                                     | Gets the probed signal track position.                        |
| [getProbeSignalAligned](#pb_getProbeSignalAligned)                             | Gets whether the probed signal is aligned.                    |
| [getProbeSignalBidirectional](#pb_getProbeSignalBidirectional)                 | Gets whether the probed signal is bidirectional.              |
| [getProbeOccupiedSignalDistance](#pb_getProbeOccupiedSignalDistance)           | Gets the probed occupied signal distance.                     |
| [getProbeOccupiedSignalNames](#pb_getProbeOccupiedSignalNames)                 | Gets the probed occupied signal names.                        |
| [getProbeOccupiedSignalPos](#pb_getProbeOccupiedSignalPos)                     | Gets the probed occupied signal track position.               |
| [getProbeOccupiedSignalAligned](#pb_getProbeOccupiedSignalAligned)             | Gets whether the probed occupied signal is aligned.           |
| [getProbeOccupiedSignalBidirectional](#pb_getProbeOccupiedSignalBidirectional) | Gets whether the probed occupied signal is bidirectional.     |
| [getProbeOccupiedSignalForced](#pb_getProbeOccupiedSignalForced)               | Gets whether the probed occupied signal is forced red.        |
| [getProbeOppositeSignalDistance](#pb_getProbeOppositeSignalDistance)           | Gets the probed opposite signal distance.                     |
| [getProbeOppositeSignalNames](#pb_getProbeOppositeSignalNames)                 | Gets the probed opposite signal names.                        |
| [getProbeOppositeSignalPos](#pb_getProbeOppositeSignalPos)                     | Gets the probed opposite signal track position.               |
| [getProbeDiscontinuityDistance](#pb_getProbeDiscontinuityDistance)             | Gets the probed track discontinuity distance.                 |
| [getProbeDiscontinuityPos](#pb_getProbeDiscontinuityPos)                       | Gets the probed track discontinuity track position.           |
| [getProbeDiscontinuityPortal](#pb_getProbeDiscontinuityPortal)                 | Gets the whether the probed track discontinuity is a portal.  |

---

### `isPhysicsEnabled`<a name="pb_isPhysicsEnabled"></a>

`isPhysicsEnabled() -> enabled: boolean`

Gets whether physics behavior is enabled.

**Returns**
- `enabled: boolean` - Whether physics behavior is enabled.

---

### `setPhysicsEnabled`<a name="pb_setPhysicsEnabled"></a>

`setPhysicsEnabled(enabled: boolean)`

Sets whether physics behavior is enabled.

**Parameters**
- `enabled: boolean` - Whether physics behavior is enabled.

---

### `allowsYawOffset`<a name="pb_allowsYawOffset"></a>

`allowsYawOffset() -> allow: boolean`

Gets whether yaw offset is allowed.

**Returns**
- `allow: boolean` - Whether yaw offset is allowed.

---

### `setAllowYawOffset`<a name="pb_setAllowYawOffset"></a>

`setAllowYawOffset(allow: boolean)`

Sets whether yaw offset is allowed.

**Parameters**
- `allow: boolean` - Whether yaw offset is allowed.

---

### `allowsPitchOffset`<a name="pb_allowsPitchOffset"></a>

`allowsPitchOffset() -> allow: boolean`

Gets whether pitch offset is allowed.

**Returns**
- `allow: boolean` - Whether pitch offset is allowed.

---

### `setAllowPitchOffset`<a name="pb_setAllowPitchOffset"></a>

`setAllowPitchOffset(allow: boolean)`

Sets whether pitch offset is allowed.

**Parameters**
- `allow: boolean` - Whether pitch offset is allowed.

---

### `allowsVerticalOffset`<a name="pb_allowsVerticalOffset"></a>

`allowsVerticalOffset() -> allow: boolean`

Gets whether vertical offset is allowed.

**Returns**
- `allow: boolean` - Whether vertical offset is allowed.

---

### `setAllowVerticalOffset`<a name="pb_setAllowVerticalOffset"></a>

`setAllowVerticalOffset(allow: boolean)`

Sets whether vertical offset is allowed.

**Parameters**
- `allow: boolean` - Whether vertical offset is allowed.

---

### `allowsLateralOffset`<a name="pb_allowsLateralOffset"></a>

`allowsLateralOffset() -> allow: boolean`

Gets whether lateral offset is allowed.

**Returns**
- `allow: boolean` - Whether lateral offset is allowed.

---

### `setAllowLateralOffset`<a name="pb_setAllowLateralOffset"></a>

`setAllowLateralOffset(allow: boolean)`

Sets whether lateral offset is allowed.

**Parameters**
- `allow: boolean` - Whether lateral offset is allowed.

---

### `allowsVerticalMovement`<a name="pb_allowsVerticalMovement"></a>

`allowsVerticalMovement() -> allow: boolean`

Gets whether vertical movement is allowed.

**Returns**
- `allow: boolean` - Whether vertical movement is allowed.

---

### `setAllowVerticalMovement`<a name="pb_setAllowVerticalMovement"></a>

`setAllowVerticalMovement(allow: boolean)`

Sets whether vertical movement is allowed.

**Parameters**
- `allow: boolean` - Whether vertical movement is allowed.

---

### `getAxleOffset`<a name="pb_getAxleOffset"></a>

`getAxleOffset() -> axleOffset: number`

Gets the vertical axle offset.

**Returns**
- `axleOffset: number` - The vertical axle offset. Range: `[-1, 1]`

---

### `setAxleOffset`<a name="pb_setAxleOffset"></a>

`setAxleOffset(axleOffset: number)`

Sets the vertical axle offset.

**Parameters**
- `axleOffset: number` - The vertical axle offset. Range: `[-1, 1]`

---

### `getMaxStress`<a name="pb_getMaxStress"></a>

`getMaxStress() -> stress: number`

Gets the maximum stress impact, which affects the drive strength of the bogie.  
Negative values reverses drive direction.

**Returns**
- `stress: number` - The maximum stress impact. Range: `[-128, 128]`

---

### `setMaxStress`<a name="pb_setMaxStress"></a>

`setMaxStress(stress: number)`

Sets the maximum stress impact, which affects the drive strength of the bogie.  
Negative values reverses drive direction.  
This function has no effect on unpowered bogies.

**Parameters**
- `stress: number` - The maximum stress impact. Range: `[-128, 128]`

---

### `getTiltStrength`<a name="pb_getTiltStrength"></a>

`getTiltStrength() -> tiltStrength: number`

Gets the tilt strength.

**Returns**
- `tiltStrength: number` - The tilt strength. Range: `[0, 1]`

---

### `setTiltStrength`<a name="pb_setTiltStrength"></a>

`setTiltStrength(tiltStrength: number)`

Sets the tilt strength.

**Parameters**
- `tiltStrength: number` - The tilt strength. Range: `[0, 1]`

---

### `getProbeDistance`<a name="pb_getProbeDistance"></a>

`getProbeDistance() -> probeDistance: number`

Gets the probe distance.  
A value greater than 0 is required for probing track points.

**Returns**
- `probeDistance: number` - The probe distance. Range: `[0, 256]`

---

### `setProbeDistance`<a name="pb_setProbeDistance"></a>

`setProbeDistance(probeDistance: number)`

Sets the probe distance.  
A value greater than 0 is required for probing track points.

**Parameters**
- `probeDistance: number` - The probe distance. Range: `[0, 256]`

---

### `getControlMode`<a name="pb_getControlMode"></a>

`getControlMode() -> mode: integer`

Gets the redstone control mode.

| Value | Mode (Powered)    | Mode (Unpowered) |
| -     | -                 | -                |
| 0     | Braking           | Braking          |
| 1     | Inverted Braking  | Inverted Braking |
| 2     | Strength          | None             |
| 3     | Inverted Strength | -                |
| 4     | None              | -                |

**Returns**
- `mode: integer` - The redstone control mode.

---

### `setControlMode`<a name="pb_setControlMode"></a>

`setControlMode(mode: integer)`

Sets the redstone control mode.

| Value | Mode (Powered)    | Mode (Unpowered) |
| -     | -                 | -                |
| 0     | Braking           | Braking          |
| 1     | Inverted Braking  | Inverted Braking |
| 2     | Strength          | None             |
| 3     | Inverted Strength | -                |
| 4     | None              | -                |

**Parameters**
- `mode: integer` - The redstone control mode.

---

### `getBrakeStrength`<a name="pb_getBrakeStrength"></a>

`getBrakeStrength() -> brakeStrength: number`

Gets the brake strength directly applied to the bogie.  
Brake strength sources include redstone, remote controllers, and computer overrides.

**Returns**
- `brakeStrength: number` - The brake strength. Range: `[0, 1]`

---

### `getGroupBrakeStrength`<a name="pb_getGroupBrakeStrength"></a>

`getGroupBrakeStrength() -> brakeStrength: number`

Gets the brake strength of the bogie including applied by the bogie group.

**Returns**
- `brakeStrength: number` - The brake strength. Range: `[0, 1]`

---

### `hasBrakeStrengthOverride`<a name="pb_hasBrakeStrengthOverride"></a>

`hasBrakeStrengthOverride() -> hasOverride: boolean`

Gets whether a brake strength override is set.

**Returns**
- `hasOverride: boolean` - Whether a brake strength override is set.

---

### `setBrakeStrengthOverride`<a name="pb_setBrakeStrengthOverride"></a>

`setBrakeStrengthOverride(brakeStrength: number)`

Sets the brake strength override.

**Parameters**
- `brakeStrength: number` - The brake strength. Range: `[0, 1]`

---

### `disableBrakeStrengthOverride`<a name="pb_disableBrakeStrengthOverride"></a>

`disableBrakeStrengthOverride()`

Disables the brake strength override.

---

### `getSteerValue`<a name="pb_getSteerValue"></a>

`getSteerValue() -> steerValue: number`

Gets the steer value directly applied to this bogie.  
Steer value sources include redstone, remote controllers, and computer overrides.  
Positive: Right, Negative: Left

**Returns**
- `steerValue: number` - The steer value. Range: `[-1, 1]`

---

### `getGroupSteerValue`<a name="pb_getGroupSteerValue"></a>

`getGroupSteerValue() -> steerValue: number`

Gets the steer value of the bogie including applied by the bogie group.  
Positive: Right, Negative: Left

**Returns**
- `steerValue: number` - The steer value. Range: `[-1, 1]`

---

### `hasSteerValueOverride`<a name="pb_hasSteerValueOverride"></a>

`hasSteerValueOverride() -> hasOverride: boolean`

Gets whether a steer value override is set.

**Returns**
- `hasOverride: boolean` - Whether a steer value override is set.

---

### `setSteerValueOverride`<a name="pb_setSteerValueOverride"></a>

`setSteerValueOverride(steerValue: number)`

Sets the steer value override.  
Positive: Right, Negative: Left

**Parameters**
- `steerValue: number` - The steer value. Range: `[-1, 1]`

---

### `disableSteerValueOverride`<a name="pb_disableSteerValueOverride"></a>

`disableSteerValueOverride()`

Disables the steer value override.

---

### `getStressMultiplier`<a name="pb_getStressMultiplier"></a>

`getStressMultiplier() -> stressMultiplier: number`

Gets the stress multiplier.
Stress multiplier sources include redstone, remote controllers, and computer overrides.  
Negative values reverse drive direction.

**Returns**
- `stressMultiplier: number` - The stress multiplier. Range: `[-1, 1]`

---

### `hasStressMultiplierOverride`<a name="pb_hasStressMultiplierOverride"></a>

`hasStressMultiplierOverride() -> hasOverride: boolean`

Gets whether a stress multiplier override is set.

**Returns**
- `stressMultiplier: number` - Whether a stress multiplier override is set.

---

### `setStressMultiplierOverride`<a name="pb_setStressMultiplierOverride"></a>

`setStressMultiplierOverride(stressMultiplier: number)`

Sets the stress multiplier override.  
Negative values reverse drive direction.  
Has no effect on unpowered bogies.

**Parameters**
- `stressMultiplier: number` - The stress multiplier. Range: `[-1, 1]`

---

### `disableStressMultiplierOverride`<a name="pb_disableStressMultiplierOverride"></a>

`disableStressMultiplierOverride()`

Disables the stress multiplier override.

---

### `hasTrack`<a name="pb_hasTrack"></a>

`hasTrack(front?: boolean) -> hasTrack: boolean`

Gets whether a track is present.

**Parameters**
- `front?: boolean` - The axle to get track presence. If absent, gets if any axle has track presence.

**Returns**
- `hasTrack: boolean` - Whether a track is present.

---

### `isDerailed`<a name="pb_isDerailed"></a>

`isDerailed(front?: boolean) -> derailed: boolean`

Gets whether a track is absent.

**Parameters**
- `front?: boolean` - The axle to get track absence. If absent, gets if any axle has track absence.

**Returns**
- `derailed: boolean` - Whether a track is absent.

---

### `getLateralCurvature`<a name="pb_getLateralCurvature"></a>

`getLateralCurvature(front?: boolean) -> curvature: number`

Gets the unsigned lateral curvature of the track.

**Parameters**
- `front?: boolean` - The axle to get lateral track curvature. If absent, gets the larger lateral curvature of the axles.

**Returns**
- `curvature: number` - The lateral track curvature, or `0` if the track is absent.

---

### `getVerticalCurvature`<a name="pb_getVerticalCurvature"></a>

`getVerticalCurvature(front?: boolean) -> curvature: number`

Gets the signed vertical curvature of the track.

**Parameters**
- `front?: boolean` - The axle to get vertical track curvature. If absent, gets the average vertical curvature of the axles.

**Returns**
- `curvature: number` - The vertical track curvature, or `0` if the track is absent.

---

### `getTrackPos`<a name="pb_getTrackPos"></a>

`getTrackPos(front: boolean) -> (x: number, y: number, z: number) | nil`

Gets the track position.

**Parameters**
- `front: boolean` - The axle to get the track position.

**Returns**
- `x: number` - The x component of the track position.
- `y: number` - The y component of the track position.
- `z: number` - The z component of the track position.
- `nil` - If the track is absent.

---

### `getTrackDir`<a name="pb_getTrackDir"></a>

`getTrackDir(front: boolean) -> (x: number, y: number, z: number) | nil`

Gets the track direction.

**Parameters**
- `front: boolean` - The axle to get the track direction.

**Returns**
- `x: number` - The x component of the track direction.
- `y: number` - The y component of the track direction.
- `z: number` - The z component of the track direction.
- `nil` - If the track is absent.

---

### `getTrackVert`<a name="pb_getTrackVert"></a>

`getTrackDir(front: boolean) -> (x: number, y: number, z: number) | nil`

Gets the track normal.

**Parameters**
- `front: boolean` - The axle to get the track normal.

**Returns**
- `x: number` - The x component of the track normal.
- `y: number` - The y component of the track normal.
- `z: number` - The z component of the track normal.
- `nil` - If the track is absent.

---

### `getProbeData`<a name="pb_getProbeData"></a>

`getProbeData(front: boolean) -> probeData: table<string, any>[]`

Gets the complete probe data.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**

- `probeData: table<string, any>[]` - The complete probe data as a list of tables, including all probed track points.

---

### `getProbeStationDistance`<a name="pb_getProbeStationDistance"></a>

`getProbeStationDistance(front: boolean) -> distance?: number`

Gets the probed station distance.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `distance?: number` - The probed station distance, or `nil` if a station is not found.

---

### `getProbeStationName`<a name="pb_getProbeStationName"></a>

`getProbeStationName(front: boolean) -> name?: string`

Gets the probed station name.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `name?: string` - The probed station name, or `nil` if a station is not found.

---

### `getProbeStationId`<a name="pb_getProbeStationId"></a>

`getProbeStationId(front: boolean) -> uuid?: string`

Gets the probed station UUID.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `uuid?: string` - The probed station UUID, or `nil` if a station is not found.

---

### `getProbeStationPos`<a name="pb_getProbeStationPos"></a>

`getProbeStationPos(front: boolean) -> (x: number, y: number, z: number) | nil`

Gets the probed station track position.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `x: number` - The x component of the station track position.
- `y: number` - The y component of the station track position.
- `z: number` - The z component of the station track position.
- `nil` - If a station is not found.

---

### `getProbeStationBlockPos`<a name="pb_getProbeStationBlockPos"></a>

`getProbeStationBlockPos(front: boolean) -> (x: integer, y: integer, z: integer) | nil`

Gets the probed station block position.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `x: integer` - The x component of the station block position.
- `y: integer` - The y component of the station block position.
- `z: integer` - The z component of the station block position.
- `nil` - If a station is not found.

---

### `getProbeStationPowered`<a name="pb_getProbeStationPowered"></a>

`getProbeStationPowered(front: boolean) -> powered?: boolean`

Gets whether the probed station is powered.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `powered?: boolean` - Whether the probed station is powered, or `nil` if a station is not found.

---

### `getProbeSignalDistance`<a name="pb_getProbeSignalDistance"></a>

`getProbeSignalDistance(front: boolean) -> distance?: number`

Gets the probed signal distance.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `distance?: number` - The probed signal distance, or `nil` if a signal is not found.

---

### `getProbeSignalNames`<a name="pb_getProbeSignalNames"></a>

`getProbeSignalNames(front: boolean) -> names?: string[]`

Gets the probed signal names.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `names?: string[]` - The probed signal names, or `nil` if a signal is not found.

---

### `getProbeSignalPos`<a name="pb_getProbeSignalPos"></a>

`getProbeSignalPos(front: boolean) -> (x: number, y: number, z: number) | nil`

Gets the probed signal track position.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `x: number` - The x component of the signal track position.
- `y: number` - The y component of the signal track position.
- `z: number` - The z component of the signal track position.
- `nil` - If a signal is not found.

---

### `getProbeSignalAligned`<a name="pb_getProbeSignalAligned"></a>

`getProbeSignalAligned(front: boolean) -> aligned?: boolean`

Gets whether the probed signal is aligned.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `aligned?: boolean` - Whether the probed signal is aligned with the bogie, or `nil` if a signal is not found.

---

### `getProbeSignalBidirectional`<a name="pb_getProbeSignalBidirectional"></a>

`getProbeSignalBidirectional(front: boolean) -> bidirectional?: boolean`

Gets whether the probed signal is bidirectional.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `bidirectional?: boolean` - Whether the probed signal is bidirectional, or `nil` if a signal is not found.

---

### `getProbeOccupiedSignalDistance`<a name="pb_getProbeOccupiedSignalDistance"></a>

`getProbeOccupiedSignalDistance(front: boolean) -> distance?: number`

Gets the probed occupied signal distance.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `distance?: number` - The probed occupied signal distance, or `nil` if an occupied signal is not found.

---

### `getProbeOccupiedSignalNames`<a name="pb_getProbeOccupiedSignalNames"></a>

`getProbeOccupiedSignalNames(front: boolean) -> names?: string[]`

Gets the probed occupied signal names.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `names?: string[]` - The probed occupied signal names, or `nil` if an occupied signal is not found.

---

### `getProbeOccupiedSignalPos`<a name="pb_getProbeOccupiedSignalPos"></a>

`getProbeOccupiedSignalPos(front: boolean) -> (x: number, y: number, z: number) | nil`

Gets the probed occupied signal track position.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `x: number` - The x component of the occupied signal track position.
- `y: number` - The y component of the occupied signal track position.
- `z: number` - The z component of the occupied signal track position.
- `nil` - If an occupied signal is not found.

---

### `getProbeOccupiedSignalAligned`<a name="pb_getProbeOccupiedSignalAligned"></a>

`getProbeOccupiedSignalAligned(front: boolean) -> aligned?: boolean`

Gets whether the probed occupied signal is aligned.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `aligned?: boolean` - Whether the probed occupied signal is aligned with the bogie, or `nil` if an occupied signal is not found.

---

### `getProbeOccupiedSignalBidirectional`<a name="pb_getProbeOccupiedSignalBidirectional"></a>

`getProbeOccupiedSignalBidirectional(front: boolean) -> bidirectional?: boolean`

Gets whether the probed occupied signal is bidirectional.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `bidirectional?: boolean` - Whether the probed occupied signal is bidirectional, or `nil` if an occupied signal is not found.

---

### `getProbeOccupiedSignalForced`<a name="pb_getProbeOccupiedSignalForced"></a>

`getProbeOccupiedSignalForced(front: boolean) -> forced?: boolean`

Gets whether the probed occupied signal is forced red.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `forced?: boolean` - Whether the probed occupied signal is forced red, or `nil` if an occupied signal is not found.

---

### `getProbeOppositeSignalDistance`<a name="pb_getProbeOppositeSignalDistance"></a>

`getProbeOppositeSignalDistance(front: boolean) -> distance?: number`

Gets the probed opposite signal distance.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `distance?: number` - The probed opposite signal distance, or `nil` if an opposite signal is not found.

---

### `getProbeOppositeSignalNames`<a name="pb_getProbeOppositeSignalNames"></a>

`getProbeOppositeSignalNames(front: boolean) -> names?: string[]`

Gets the probed opposite signal names.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `names?: string[]` - The probed opposite signal names, or `nil` if an opposite signal is not found.

---

### `getProbeOppositeSignalPos`<a name="pb_getProbeOppositeSignalPos"></a>

`getProbeOppositeSignalPos(front: boolean) -> (x: number, y: number, z: number) | nil`

Gets the probed opposite signal track position.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `x: number` - The x component of the opposite signal track position.
- `y: number` - The y component of the opposite signal track position.
- `z: number` - The z component of the opposite signal track position.
- `nil` - If an opposite signal is not found.

---

### `getProbeDiscontinuityDistance`<a name="pb_getProbeDiscontinuityDistance"></a>

`getProbeDiscontinuityDistance(front: boolean) -> distance?: number`

Gets the probed track discontinuity distance.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `distance?: number` - The probed track discontinuity distance, or `nil` if a track discontinuity is not found.

---

### `getProbeDiscontinuityPos`<a name="pb_getProbeDiscontinuityPos"></a>

`getProbeDiscontinuityPos(front: boolean) -> (x: number, y: number, z: number) | nil`

Gets the probed track discontinuity track position.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `x: number` - The x component of the track discontinuity track position.
- `y: number` - The y component of the track discontinuity track position.
- `z: number` - The z component of the track discontinuity track position.
- `nil` - If a track discontinuity is not found.

---

### `getProbeDiscontinuityPortal`<a name="pb_getProbeDiscontinuityPortal"></a>

`getProbeDiscontinuityPortal(front: boolean) -> portal?: boolean`

Gets the whether the probed track discontinuity is a portal.

**Parameters**
- `front: boolean` - The axle to get the probe data.

**Returns**
- `forced?: boolean` - Whether the probed track discontinuity is a portal, or `nil` if a track discontinuity is not found.

# Bogie Probe Reader<a name="pr"></a>

## Functions

| Name                                 | Description                             |
| -                                    | -                                       |
| [getTargetPos](#pr_getTargetPos)     | Gets the targeted bogie block position. |
| [setTargetPos](#pr_setTargetPos)     | Sets the targeted bogie block position. |
| [getTargetFront](#pr_getTargetFront) | Gets the targeted axle.                 |
| [setTargetFront](#pr_setTargetFront) | Sets the targeted axle.                 |
| [getMode](#pr_getMode)               | Gets the reader mode.                   |
| [setMode](#pr_setMode)               | Sets the reader mode.                   |
| [getFilter](#pr_getFilter)           | Gets the name filter.                   |
| [setFilter](#pr_setFilter)           | Sets the name filter.                   |
| [getMinDistance](#pr_getMinDistance) | Gets the minimum probe distance.        |
| [setMinDistance](#pr_setMinDistance) | Sets the minimum probe distance.        |
| [getMaxDistance](#pr_getMaxDistance) | Gets the maximum probe distance.        |
| [setMaxDistance](#pr_setMaxDistance) | Sets the maximum probe distance.        |

---

### `getTargetPos`<a name="pr_getTargetPos"></a>

`getTargetPos() -> x: integer, y: integer, z: integer`

Gets the targeted bogie block position.

**Returns**
- `x: integer` - The x component of the targeted bogie block position.
- `y: integer` - The y component of the targeted bogie block position.
- `z: integer` - The z component of the targeted bogie block position.

---

### `setTargetPos`<a name="pr_setTargetPos"></a>

`setTargetPos(x: integer, y: integer, z: integer)`

Sets the targeted bogie block position.

**Parameters**
- `x: integer` - The x component of the targeted bogie block position.
- `y: integer` - The y component of the targeted bogie block position.
- `z: integer` - The z component of the targeted bogie block position.

---

### `getTargetFront`<a name="pr_getTargetFront"></a>

`getTargetFront() -> front: boolean`

Gets the targeted axle.

**Returns**
- `front: boolean` - The targeted axle.

---

### `setTargetFront`<a name="pr_setTargetFront"></a>

`setTargetFront(front: boolean)`

Sets the targeted axle.

**Parameters**
- `front: boolean` - The targeted axle.

---

### `getMode`<a name="pr_getMode"></a>

`getMode() -> mode: integer`

Gets the reader mode.

| Value | Mode                |
| -     | -                   |
| 0     | Occupied Signal     |
| 1     | Aligned Signal      |
| 2     | Opposite Signal     |
| 3     | Any Signal          |
| 4     | Unpowered Station   |
| 5     | Powered Station     |
| 6     | Any Station         |
| 7     | Track Discontinuity |

**Returns**
- `mode: integer` - The reader mode.

---

### `setMode`<a name="pr_setMode"></a>

`setMode(mode: integer)`

Sets the reader mode.

| Value | Mode                |
| -     | -                   |
| 0     | Occupied Signal     |
| 1     | Aligned Signal      |
| 2     | Opposite Signal     |
| 3     | Any Signal          |
| 4     | Unpowered Station   |
| 5     | Powered Station     |
| 6     | Any Station         |
| 7     | Track Discontinuity |

**Parameters**
- `mode: integer` - The reader mode.

---

### `getFilter`<a name="pr_getFilter"></a>

`getFilter() -> filter: string`

Gets the name filter.

**Returns**
- `filter: string` - The name filter.

---

### `setFilter`<a name="pr_setFilter"></a>

`setFilter() -> filter: string`

Sets the name filter.

**Parameters**
- `filter: string` - The name filter.

---

### `getMinDistance`<a name="pr_getMinDistance"></a>

`getMinDistance() -> distance: number`

Gets the minimum probe distance.

**Returns**
- `distance: number` - The minimum probe distance.

---

### `setMinDistance`<a name="pr_setMinDistance"></a>

`setMinDistance(distance: number)`

Sets the minimum probe distance.

**Parameters**
- `distance: number` - The minimum probe distance.

---

### `getMaxDistance`<a name="pr_getMaxDistance"></a>

`getMaxDistance() -> distance: number`

Gets the maximum probe distance.

**Returns**
- `distance: number` - The maximum probe distance.

---

### `setMaxDistance`<a name="pr_setMaxDistance"></a>

`setMaxDistance(distance: number)`

Sets the maximum probe distance.

**Parameters**
- `distance: number` - The maximum probe distance.

# Bogie Remote Controller<a name="rc"></a>

## Functions

| Name                             | Description                             |
| -                                | -                                       |
| [getTargetPos](#rc_getTargetPos) | Gets the targeted bogie block position. |
| [setTargetPos](#rc_setTargetPos) | Sets the targeted bogie block position. |
| [getMode](#rc_getMode)           | Gets the controller mode.               |
| [setMode](#rc_setMode)           | Sets the controller mode.               |

---

### `getTargetPos`<a name="rc_getTargetPos"></a>

`getTargetPos() -> x: integer, y: integer, z: integer`

Gets the targeted bogie block position.

**Returns**
- `x: integer` - The x component of the targeted bogie block position.
- `y: integer` - The y component of the targeted bogie block position.
- `z: integer` - The z component of the targeted bogie block position.

---

### `setTargetPos`<a name="rc_setTargetPos"></a>

`setTargetPos(x: integer, y: integer, z: integer)`

Sets the targeted bogie block position.

**Parameters**
- `x: integer` - The x component of the targeted bogie block position.
- `y: integer` - The y component of the targeted bogie block position.
- `z: integer` - The z component of the targeted bogie block position.

---

### `getMode`<a name="rc_getMode"></a>

`getMode() -> mode: integer`

Gets the controller mode.

| Value | Mode                     |
| -     | -                        |
| 0     | Braking                  |
| 1     | Inverted Braking         |
| 2     | Left Steering            |
| 3     | Right Steering           |
| 4     | Toggle Vertical Movement |
| 5     | Toggle Physics Behavior  |
| 6     | Drive Strength           |
| 7     | Inverted Drive Strength  |

**Returns**
- `mode: integer` - The controller mode.

---

### `setMode`<a name="rc_setMode"></a>

`setMode(mode: integer)`

Sets the controller mode.

| Value | Mode                     |
| -     | -                        |
| 0     | Braking                  |
| 1     | Inverted Braking         |
| 2     | Left Steering            |
| 3     | Right Steering           |
| 4     | Toggle Vertical Movement |
| 5     | Toggle Physics Behavior  |
| 6     | Drive Strength           |
| 7     | Inverted Drive Strength  |

**Parameters**
- `mode: integer` - The controller mode.

# Track Switch<a name="ts"></a>

## Functions

| Name                     | Description            |
| -                        | -                      |
| [getState](#ts_getState) | Gets the switch state. |
| [setState](#ts_setState) | Sets the switch state. |

---

### `getState`<a name="ts_getState"></a>

`getMode() -> state: integer`

Gets the switch state.

| Value | State    |
| -     | -        |
| 0     | Straight |
| 1     | Left     |
| 2     | Right    |

**Returns**
- `state: integer` - The switch state.

---

### `setState`<a name="ts_setState"></a>

`setState(state: integer)`

Sets the switch state.

| Value | State    |
| -     | -        |
| 0     | Straight |
| 1     | Left     |
| 2     | Right    |

**Parameters**
- `state: integer` - The switch state.