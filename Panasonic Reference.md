# Panasonic Reference
Supported camera models: AW‑UE70WP, AW‑UE70KP, AW‑UE70WE, AW‑UE70KE
### Constans
```
const (
    RemoteCAM1 = iota
    RemoteCAM2
    RemoteCAM3
    RemoteCAM4
)
```

### type AWAutoFocus
AWAutoFocus configures the camera's autofocus functionality.

```
type AWAutoFocus struct {
    AutoFocus Toggle
}
```
**func (\*AWAutoFocus) Acceptable**

`func (a *AWAutoFocus) Acceptable() bool`

#### func (*AWAutoFocus) Response
`func (a *AWAutoFocus) Response() AWResponse`
### type AWAutoFocusAlternate
AWAutoFocusAlternate enables or disables the camera autofocus mode

This reques is equivalent to the AWAutoFocus but has a different on-wire representation. Most cameras send both commands to improve compatibility.

```
type AWAutoFocusAlternate struct {
    Enabled Toggle
}
```
#### func (*AWAutoFocusAlternate) Acceptable
`func (a *AWAutoFocusAlternate) Acceptable() bool`
#### func (*AWAutoFocusAlternate) Response
`func (a *AWAutoFocusAlternate) Response() AWResponse`
### type AWAutoFocusQuery
AWAutoFocusQuery requests information about the current autofocus status.

`type AWAutoFocusQuery struct{}`

#### func (*AWAutoFocusQuery) Acceptable
`func (a *AWAutoFocusQuery) Acceptable() bool`

#### func (*AWAutoFocusQuery) Response
`func (a *AWAutoFocusQuery) Response() AWResponse`
### type AWAutoFocusQueryAlternate
AWAutoFocusQueryAlternate requests the current AWAutoFocusAlternate.

`type AWAutoFocusQueryAlternate struct{}`
#### func (*AWAutoFocusQueryAlternate) Acceptable
`func (a *AWAutoFocusQueryAlternate) Acceptable() bool`
#### func (*AWAutoFocusQueryAlternate) Response
`func (a *AWAutoFocusQueryAlternate) Response() AWResponse`
### type AWAutoIris
AWAutoIris configures the camera automatic iris control
```
type AWAutoIris struct {
    AutoIris Toggle
}
```
#### func (*AWAutoIris) Acceptable
`func (a *AWAutoIris) Acceptable() bool`
#### func (*AWAutoIris) Response
`func (a *AWAutoIris) Response() AWResponse`
### type AWAutoIrisAlternate
```
type AWAutoIrisAlternate struct {
    Enabled Toggle
}
```
#### func (*AWAutoIrisAlternate) Acceptable
`func (a *AWAutoIrisAlternate) Acceptable() bool`
#### func (*AWAutoIrisAlternate) Response
`func (a *AWAutoIrisAlternate) Response() AWResponse`
### type AWAutoIrisQuery
AWAutoIrisQuery requests the current automatic iris control configuration.

`type AWAutoIrisQuery struct{}`
#### func (*AWAutoIrisQuery) Acceptable
`func (a *AWAutoIrisQuery) Acceptable() bool`
#### func (*AWAutoIrisQuery) Response
`func (a *AWAutoIrisQuery) Response() AWResponse`
### type AWAutoIrisQueryAlternate
AWAutoIrisQueryAlternate requests the current AWAutoIrisAlternate.

`type AWAutoIrisQueryAlternate struct{}`

#### func (*AWAutoIrisQueryAlternate) Acceptable

`func (a *AWAutoIrisQueryAlternate) Acceptable() bool`

#### func (*AWAutoIrisQueryAlternate) Response

`func (a *AWAutoIrisQueryAlternate) Response() AWResponse`
### type AWCombinedIrisInfo
AWCombinedIrisInfo is a response to AWCombinedIrisQuery.

```
type AWCombinedIrisInfo struct {
    Iris     ScaleUnit
    AutoIris Toggle
}
```
### type AWCombinedIrisQuery
AWCombinedIrisQuery requests the current iris position and configuration.

`type AWCombinedIrisQuery struct{}`

#### func (*AWCombinedIrisQuery) Acceptable

`func (a *AWCombinedIrisQuery) Acceptable() bool`

#### func (*AWCombinedIrisQuery) Response

`func (a *AWCombinedIrisQuery) Response() AWResponse`
### type AWContrastLevel
AW contrast level is the contrast level configuration of the camera. In case of AW-UE70, -100 equals to -10, +100 equals to +10 visible in OSD

```
type AWContrastLevel struct {
    Level CenteredScale
}
```
#### func (*AWContrastLevel) Acceptable

`func (a *AWContrastLevel) Acceptable() bool`

#### func (*AWContrastLevel) Response

`func (a *AWContrastLevel) Response() AWResponse`
### type AWContrastLevelQuery
AWContrastLevelQuery requests the current AWContrastLevel.

`type AWContrastLevelQuery struct{}`

#### func (*AWContrastLevelQuery) Acceptable

`func (a *AWContrastLevelQuery) Acceptable() bool`

#### func (*AWContrastLevelQuery) Response

`func (a *AWContrastLevelQuery) Response() AWResponse`
### type AWErrNo
AWErrNo is the error number within the Panasonic AW protocol

type AWErrNo int
```
const (
    AWErrUnsupported  AWErrNo = 1 // The command is not understood by the device
    AWErrBusy         AWErrNo = 2 // The device is not ready for the command
    AWErrUnacceptable AWErrNo = 3 // The command values are not acceptable

)
```
### type AWError
AWError is an error response over the Panasonic AW protocol
```
type AWError struct {
    No   AWErrNo // The error number reported
    Flag string  // The textual flag reported (usually the begining of command)
    // contains filtered or unexported fields
}
```
#### func NewAWError

`func NewAWError(n AWErrNo, c AWRequest) *AWError`

NewAWError creates an AWError as a Panasonic device would. This is intended for simulating errors as a proxy or virtual device.
#### func (*AWError) Error

`func (e *AWError) Error() string`

Error implements the error interface This is intended for the ability to return Panasonic errors as go error
### type AWFocus
AWFocus commands a continuous focus movement with a given speed.
```
type AWFocus struct {
    Focus ContinuousSpeed
}
```
#### func (*AWFocus) Acceptable

`func (a *AWFocus) Acceptable() bool`

#### func (*AWFocus) Response

`func (a *AWFocus) Response() AWResponse`
### type AWFocusQuery
AWFocusQuery is a request for the current focus position.

`type AWFocusQuery struct{}`

##### func (*AWFocusQuery) Acceptable

`func (a *AWFocusQuery) Acceptable() bool`

#### func (*AWFocusQuery) Response

`func (a *AWFocusQuery) Response() AWResponse`
### type AWFocusQueryAlternate
AWFocusQueryAlternate requests informationabout the current focus position. This is functionally equivalent to an AWFocusQuery request, but it is sent as a different command to the camera. Yields AWFocusResponseAlternate instead of AWFocusTo.

`type AWFocusQueryAlternate struct{}`

#### func (*AWFocusQueryAlternate) Acceptable

`func (a *AWFocusQueryAlternate) Acceptable() bool`

#### func (*AWFocusQueryAlternate) Response

`func (a *AWFocusQueryAlternate) Response() AWResponse`
### type AWFocusResponseAlternate
AWFocusResponseAlternate is the answer to AWFocusQueryAlternate requests

```
type AWFocusResponseAlternate struct {
    Focus ScaleUnit
}
```
### type AWFocusTo
AWFocusTo commands a focus movement to a specific position on the scale.
```
type AWFocusTo struct {
    Focus ScaleUnit
}
```
#### func (*AWFocusTo) Acceptable

`func (a *AWFocusTo) Acceptable() bool`

#### func (*AWFocusTo) Response

`func (a *AWFocusTo) Response() AWResponse`
### type AWHandler
```
type AWHandler interface {
    AWCommand(AWRequest) (AWResponse, error)
    AWBatch() ([]AWResponse, error)
}
```
### type AWHealthQuery

`type AWHealthQuery struct{}`

#### func (*AWHealthQuery) Acceptable

`func (a *AWHealthQuery) Acceptable() bool`

#### func (*AWHealthQuery) Response

`func (a *AWHealthQuery) Response() AWResponse`
### type AWHealthStatus
AWHealthStatus is information about the camera's phisical health

The camera documentation refers to these as error codes. We intentionally don't use the term "error" because these are different from both go errors and error replies.
```
type AWHealthStatus struct {
    Code HealthCode
}
```
### type AWInstall
AWInstall configures the installation position of the camera.

This setting impacts image orientation and continous control directions
```
type AWInstall struct {
    Position InstallSwitch
}
```
#### func (*AWInstall) Acceptable

`func (a *AWInstall) Acceptable() bool`

#### func (*AWInstall) Response

`func (a *AWInstall) Response() AWResponse`
### type AWInstallQuery
AWInstallQuery queries the configured installation position.

See AWInstall for response format.

`type AWInstallQuery struct{}`

#### func (*AWInstallQuery) Acceptable

`func (a *AWInstallQuery) Acceptable() bool`

#### func (*AWInstallQuery) Response

`func (a *AWInstallQuery) Response() AWResponse`
### type AWIris
AWIris commands the camera iris to a specific value, just like AWIrisTo.

Although syntactically alike, this is *not* a continous movement. This command is important for compatibility, but new codes should prefer AWIrisTo.

```
type AWIris struct {
    Iris LimitedScaleUnit
}
```
#### func (*AWIris) Acceptable

`func (a *AWIris) Acceptable() bool`

#### func (*AWIris) Response

`func (a *AWIris) Response() AWResponse`
### type AWIrisAlternate
AWIrisAlternate is functionally identical to AWIris and AWIrisTo but uses a different scale and on-wire representation. Minimum acceptable value is 0, maximum is 1023.

```
type AWIrisAlternate struct {
    Iris int
}
```

#### func (*AWIrisAlternate) Acceptable

`func (a *AWIrisAlternate) Acceptable() bool`

#### func (*AWIrisAlternate) Response

`func (a *AWIrisAlternate) Response() AWResponse`
### type AWIrisAlternate2
AWIrisAlternate2 is functionally identical to AWIrisQueryAlternate, AWIrisTo and AWIris, but uses yet another scale. Valid values are between 0 and 255
```
type AWIrisAlternate2 struct {
    Iris int
}
```
#### func (*AWIrisAlternate2) Acceptable

`func (a *AWIrisAlternate2) Acceptable() bool`

#### func (*AWIrisAlternate2) Response

`func (a *AWIrisAlternate2) Response() AWResponse`
### type AWIrisQuery
AWIrisQuery requests information about the current iris position.

`type AWIrisQuery struct{}`

#### func (*AWIrisQuery) Acceptable

`func (a *AWIrisQuery) Acceptable() bool`

#### func (*AWIrisQuery) Response

`func (a *AWIrisQuery) Response() AWResponse`
### type AWIrisQueryAlternate
AWIrisQueryAlternate requests the current AWIrisAlternate.

`type AWIrisQueryAlternate struct{}`

#### func (*AWIrisQueryAlternate) Acceptable

`func (a *AWIrisQueryAlternate) Acceptable() bool`

#### func (*AWIrisQueryAlternate) Response

`func (a *AWIrisQueryAlternate) Response() AWResponse`

### type AWIrisQueryAlternate2

AWIrisQueryAlternate2 requests the current AWIrisAlternate2.

`type AWIrisQueryAlternate2 struct{}`

#### func (*AWIrisQueryAlternate2) Acceptable
`func (a *AWIrisQueryAlternate2) Acceptable() bool`
#### func (*AWIrisQueryAlternate2) Response
`func (a *AWIrisQueryAlternate2) Response() AWResponse`

### type AWIrisTo

AWIrisTo commands the camera to set the iris to a specific value.

```
type AWIrisTo struct {
    Iris ScaleUnit
}
```

#### func (*AWIrisTo) Acceptable
`func (a *AWIrisTo) Acceptable() bool`
#### func (*AWIrisTo) Response
`func (a *AWIrisTo) Response() AWResponse`

### type AWLensInformation
AWLensInformation is a response returning combined lens status information

This information may be queried by AWLensInformationQuery, but also sent
periodically as a notification if AWLensInformationNotify is enabled.

```
type AWLensInformation struct {
    Zoom  ScaleUnit
    Focus ScaleUnit
    Iris  ScaleUnit
}
```
### type AWLensInformationAlternate

AWLensInformationAlternate is equal to AWLensInformation but has a different
wire representation.

```
type AWLensInformationAlternate struct {
    Zoom  ScaleUnit
    Focus ScaleUnit
    Iris  ScaleUnit
}
```
#### func (*AWLensInformationAlternate) Acceptable
`func (a *AWLensInformationAlternate) Acceptable() bool`
#### func (*AWLensInformationAlternate) Response
`func (a *AWLensInformationAlternate) Response() AWResponse`

### type AWLensInformationAlternateQuery

AWLensInformationAlternateQuery requests the current AWLensInformationAlternate.

`type AWLensInformationAlternateQuery struct{}`

#### func (*AWLensInformationAlternateQuery) Acceptable
`func (a *AWLensInformationAlternateQuery) Acceptable() bool`
#### func (*AWLensInformationAlternateQuery) Response
`func (a *AWLensInformationAlternateQuery) Response() AWResponse`

### type AWLensInformationNotify
AWLensInformationNotify configures the automatic sending of AWLensInformation.
```
type AWLensInformationNotify struct {
    Enabled Toggle
}
```
#### func (*AWLensInformationNotify) Acceptable
`func (a *AWLensInformationNotify) Acceptable() bool`
#### func (*AWLensInformationNotify) Response
`func (a *AWLensInformationNotify) Response() AWResponse`

### type AWLensInformationNotifyQuery
AWLensInformationNotifyQuery requests the current AWLensInformationNofity.

`type AWLensInformationNotifyQuery struct{}`

#### func (*AWLensInformationNotifyQuery) Acceptable
`func (a *AWLensInformationNotifyQuery) Acceptable() bool`
#### func (*AWLensInformationNotifyQuery) Response
`func (a *AWLensInformationNotifyQuery) Response() AWResponse`

### type AWLensInformationQuery

`type AWLensInformationQuery struct{}`

#### func (*AWLensInformationQuery) Acceptable
`func (a *AWLensInformationQuery) Acceptable() bool`
#### func (*AWLensInformationQuery) Response
`func (a *AWLensInformationQuery) Response() AWResponse`
### type AWNDFilter
AWNDFilter configures the ND filter on the camera.
```
type AWNDFilter struct {
    Level NDFilter
}
```

#### func (*AWNDFilter) Acceptable
`func (a *AWNDFilter) Acceptable() bool`
#### func (*AWNDFilter) Response
`func (a *AWNDFilter) Response() AWResponse`

### type AWNDFilterQuery
AWNDFilterQuery requests the current ND filter level.

`type AWNDFilterQuery struct{}`

#### func (*AWNDFilterQuery) Acceptable
`func (a *AWNDFilterQuery) Acceptable() bool`
#### func (*AWNDFilterQuery) Response
`func (a *AWNDFilterQuery) Response() AWResponse`

### type AWOSDMenu
AWOSDMenu configures the on-screen visible camera menu
```
type AWOSDMenu struct {
    Display Toggle
}
```
#### func (*AWOSDMenu) Acceptable
`func (a *AWOSDMenu) Acceptable() bool`
#### func (*AWOSDMenu) Response
`func (a *AWOSDMenu) Response() AWResponse`

### type AWOSDMenuQuery
AWOSDMenuQuery requests an AWOSDMenu status information.

`type AWOSDMenuQuery struct{}`
#### func (*AWOSDMenuQuery) Acceptable
`func (a *AWOSDMenuQuery) Acceptable() bool`
#### func (*AWOSDMenuQuery) Response
`func (a *AWOSDMenuQuery) Response() AWResponse`
### type AWOneTouchFocus

AWOneTouchFocus instruct the camrea to autofocus one time only

```
type AWOneTouchFocus struct {
    Parameter int // this parameter is meaningless, but it's there anyway
}
```
#### func (*AWOneTouchFocus) Acceptable
`func (a *AWOneTouchFocus) Acceptable() bool`
#### func (*AWOneTouchFocus) Response
`func (a *AWOneTouchFocus) Response() AWResponse`
### type AWOptionSwitch

AWOptionSwitch enables or disables the camera option. This is night-mode for
all supported cameras.

```
type AWOptionSwitch struct {
    Enable Toggle
}
```
#### func (*AWOptionSwitch) Acceptable
`func (a *AWOptionSwitch) Acceptable() bool`
#### func (*AWOptionSwitch) Response
`func (a *AWOptionSwitch) Response() AWResponse`

### type AWOptionSwitchQuery
AWOptionSwitchQuery requests the status of the camera option. This is
night-mode for all supported cameras.

`type AWOptionSwitchQuery struct{}`
#### func (*AWOptionSwitchQuery) Acceptable
`func (a *AWOptionSwitchQuery) Acceptable() bool`
#### func (*AWOptionSwitchQuery) Response
`func (a *AWOptionSwitchQuery) Response() AWResponse`

### type AWPan
AWPan commands a continuous pan movement

See ContinuousSpeed for details. To coordinate Pan and Tilt movements,
prefer AWPanTilt instead.

```
type AWPan struct {
    Pan ContinuousSpeed
}
```
#### func (*AWPan) Acceptable
`func (a *AWPan) Acceptable() bool`
#### func (*AWPan) Response
`func (a *AWPan) Response() AWResponse`

### type AWPanTilt
AWPanTilt commands a continuous pan and tilt movement.
This is the roughly the same as AWPan and AWTilt, but avoids the timing
issues of commanding them separately.
See ContinuousSpeed for details.

```
type AWPanTilt struct {
    Pan  ContinuousSpeed
    Tilt ContinuousSpeed
}
```

#### func (*AWPanTilt) Acceptable
`func (a *AWPanTilt) Acceptable() bool`
#### func (*AWPanTilt) Response
`func (a *AWPanTilt) Response() AWResponse`

### type AWPanTiltBy
AWPanTiltBy commands a movement relative to the cameras current
position. See MoveUnit for details on values

```
type AWPanTiltBy struct {
    Pan  MoveUnit
    Tilt MoveUnit
}
```
#### func (*AWPanTiltBy) Acceptable
`func (a *AWPanTiltBy) Acceptable() bool`
#### func (*AWPanTiltBy) Response
`func (a *AWPanTiltBy) Response() AWResponse`

### type AWPanTiltQuery
AWPanTiltQuery requests the current pan and tilt position of the camera.

Note that cameras typically report a coordinates which only approximately
match their commanded position. If the camera is commanded to move it's
reported position, it may also move to a different approximation of it.

`type AWPanTiltQuery struct{}`

#### func (*AWPanTiltQuery) Acceptable
`func (a *AWPanTiltQuery) Acceptable() bool`
#### func (*AWPanTiltQuery) Response
`func (a *AWPanTiltQuery) Response() AWResponse`
### type AWPanTiltSpeedBy
AWPanTiltSpeedBy commands a movement relative to the cameras current
position via a given speed. See MoveUnit and SpeedUnit for details on values.

```
type AWPanTiltSpeedBy struct {
    Pan   MoveUnit
    Tilt  MoveUnit
    Speed SpeedUnit
}
```
#### func (*AWPanTiltSpeedBy) Acceptable
`func (a *AWPanTiltSpeedBy) Acceptable() bool`
#### func (*AWPanTiltSpeedBy) Response
`func (a *AWPanTiltSpeedBy) Response() AWResponse`

### type AWPanTiltSpeedTo
AWPanTiltSpeedTo command manages the absolute pan and tilt position to be
reached at a given speed. See MoveUnit and SpeedUnit for details on values

```
type AWPanTiltSpeedTo struct {
    Pan   MoveUnit
    Tilt  MoveUnit
    Speed SpeedUnit
}
```
#### func (*AWPanTiltSpeedTo) Acceptable
`func (a *AWPanTiltSpeedTo) Acceptable() bool`
#### func (*AWPanTiltSpeedTo) Response
`func (a *AWPanTiltSpeedTo) Response() AWResponse`

### type AWPanTiltTo
AWPanTiltTo command manages the absolute pan and tilt position of the camera
```
type AWPanTiltTo struct {
    Pan  MoveUnit
    Tilt MoveUnit
}
```
#### func (*AWPanTiltTo) Acceptable
`func (a *AWPanTiltTo) Acceptable() bool`
#### func (*AWPanTiltTo) Response
`func (a *AWPanTiltTo) Response() AWResponse`

### type AWPower
AWPower command manages the Power On / Standby state of the camera.
```
type AWPower struct {
    Power PowerSwitch
    // contains filtered or unexported fields
}
```

#### func (*AWPower) Acceptable
`func (a *AWPower) Acceptable() bool`
#### func (*AWPower) Response
`func (a *AWPower) Response() AWResponse`

### type AWPowerQuery

`type AWPowerQuery struct{}`

#### func (*AWPowerQuery) Acceptable
`func (a *AWPowerQuery) Acceptable() bool`
#### func (*AWPowerQuery) Response
`func (a *AWPowerQuery) Response() AWResponse`

### type AWPreset
AWPreset is a generic reply, indicating the affected preset number.

Most requests affecting presets will return this response instead of
themselves.
```
type AWPreset struct {
    Preset Preset
}
```

### type AWPresetClear
AWPresetClear cleares the specified preset position data.
```
type AWPresetClear struct {
    Preset Preset
}
```

#### func (*AWPresetClear) Acceptable
`func (a *AWPresetClear) Acceptable() bool`
#### func (*AWPresetClear) Response
`func (a *AWPresetClear) Response() AWResponse`
### type AWPresetEntries
AWPresetEntries returns a bitmask of the stored presets.

Due the the on-wire representation, a single command can not represent all
100 presets available. Presets are returned in groups of 40, defined by
the offset parameter:
offset(0) -> preset 0-39
offset(1) -> preset 40-79
offset(2) -> preset 80-119 (unused above 99)
You can use the Apply and Mask helper functions on Offset to process the Bits

```
type AWPresetEntries struct {
    Bits   Bits64
    Offset Offset
}
```

### type AWPresetEntriesQuery

```
type AWPresetEntriesQuery struct {
    Offset Offset
}
```
#### func (*AWPresetEntriesQuery) Acceptable
`func (a *AWPresetEntriesQuery) Acceptable() bool`
#### func (*AWPresetEntriesQuery) Response
`func (a *AWPresetEntriesQuery) Response() AWResponse`
### type AWPresetFreeze
AWPresetFreeze configures camera image freeze during preset operations.
```
type AWPresetFreeze struct {
    Freeze Toggle
}
```
#### func (*AWPresetFreeze) Acceptable
`func (a *AWPresetFreeze) Acceptable() bool`
#### func (*AWPresetFreeze) Response
`func (a *AWPresetFreeze) Response() AWResponse`

### type AWPresetFreezeQuery

AWPresetFreezeQuery requests the current AWPresetFreeze setting.

`type AWPresetFreezeQuery struct{}`
#### func (*AWPresetFreezeQuery) Acceptable
`func (a *AWPresetFreezeQuery) Acceptable() bool`
#### func (*AWPresetFreezeQuery) Response
`func (a *AWPresetFreezeQuery) Response() AWResponse`

### type AWPresetPlayback
AWPresetPlayback is a response indicating a preset position has just been
reached by the camera.

This indicates that a camera has reached a specific preset location that it
was previously commanded to.

```
type AWPresetPlayback struct {
    Preset Preset
}
```
### type AWPresetQuery
AWPresetQuery returns the last preset position the camera was commanded to.

`type AWPresetQuery struct{}`
#### func (*AWPresetQuery) Acceptable
`func (a *AWPresetQuery) Acceptable() bool`
#### func (*AWPresetQuery) Response
`func (a *AWPresetQuery) Response() AWResponse`
### type AWPresetRecall
AWPresetRecall commands the camera to obtain the specified preset position.
```
type AWPresetRecall struct {
    Preset Preset
}
```
#### func (*AWPresetRecall) Acceptable
`func (a *AWPresetRecall) Acceptable() bool`
#### func (*AWPresetRecall) Response
`func (a *AWPresetRecall) Response() AWResponse`
### type AWPresetRegister
AWPresetRegister saves the current camera position as a preset.
```
type AWPresetRegister struct {
    Preset Preset
}
```
#### func (*AWPresetRegister) Acceptable
`func (a *AWPresetRegister) Acceptable() bool`
#### func (*AWPresetRegister) Response
`func (a *AWPresetRegister) Response() AWResponse`
### type AWPresetSpeed
AWPresetSpeed configures the speed at which presets are recalled.
```
type AWPresetSpeed struct {
    Speed HighSpeedUnit
}
```
#### func (*AWPresetSpeed) Acceptable
`func (a *AWPresetSpeed) Acceptable() bool`
#### func (*AWPresetSpeed) Response
`func (a *AWPresetSpeed) Response() AWResponse`
### type AWPresetSpeedQuery
AWPresetSpeedQuery requests the current AWPresetSpeed setting.

`type AWPresetSpeedQuery struct{}`
#### func (*AWPresetSpeedQuery) Acceptable
`func (a *AWPresetSpeedQuery) Acceptable() bool`
#### func (*AWPresetSpeedQuery) Response
`func (a *AWPresetSpeedQuery) Response() AWResponse`
### type AWPresetSpeedTable
```
type AWPresetSpeedTable struct {
    Table SpeedTable
}
```
#### func (*AWPresetSpeedTable) Acceptable
`func (a *AWPresetSpeedTable) Acceptable() bool`
#### func (*AWPresetSpeedTable) Response
`func (a *AWPresetSpeedTable) Response() AWResponse`
### type AWRequest
AWRequest is the interface implemented by all commands sent to a camera
To process an AWRequest other than proxying, the application should
type-assert it to the specific implementation.
```
type AWRequest interface {
    // Acceptable returns whether the values of this command are within their
    // acceptable range.
    //
    // This function aims to follow the Panasonic behavior closely, returning
    // false exactly when an AWErrUnacceptable would be returned by a device.
    Acceptable() bool
    // Response returns an AWResponse object that the requeset is expected to be
    // replied with.
    //
    // This function often returns the receiver object itself, request should be
    // processed before any changes are made to the returned response.
    //
    // The actual response returned by a device may be of a different type.
    Response() AWResponse
    // contains filtered or unexported methods
}
```
### type AWResponse
AWResponse is the interface implemented by all responses sent from a camera.

To confirm success of an operation, the Ok() method can be used. For any
further information, the application has to type-assert the response to the
specific implementation.
```
type AWResponse interface {
    // contains filtered or unexported methods
}
```
### type AWSoftwareVersion
AWSoftwareVersion indicates the software version running on the camera

Software version information is rarely useful in itself, but it is sent as a
heartbeat every 60 seconds by the camera when no other notifications took
place.
```
type AWSoftwareVersion struct {
    Component int
    Major     int
    Minor     int
    Flag      byte
    Revision  int
    Mode      int
}
```
### type AWSoftwareVersionQuery
AWSoftwareVersionQuery is a request to query the software version.
```
type AWSoftwareVersionQuery struct {
    Component int
}
```
#### func (*AWSoftwareVersionQuery) Acceptable
`func (a *AWSoftwareVersionQuery) Acceptable() bool`
#### func (*AWSoftwareVersionQuery) Response
`func (a *AWSoftwareVersionQuery) Response() AWResponse`
### type AWSpeedWithZoom
AWSpeedWithZoom sets the Pan-Tilt speed slower when zoomed in.
```
type AWSpeedWithZoom struct {
    EnableSlowdown Toggle
}
```
#### func (*AWSpeedWithZoom) Acceptable
`func (a *AWSpeedWithZoom) Acceptable() bool`
#### func (*AWSpeedWithZoom) Response
`func (a *AWSpeedWithZoom) Response() AWResponse`
### type AWSpeedWithZoomQuery
AWSpeedWithZoomQuery requests the status of speed with zoom slowdown

`type AWSpeedWithZoomQuery struct{}`
#### func (*AWSpeedWithZoomQuery) Acceptable
`func (a *AWSpeedWithZoomQuery) Acceptable() bool`
#### func (*AWSpeedWithZoomQuery) Response
`func (a *AWSpeedWithZoomQuery) Response() AWResponse`
### type AWTallyEnable
AWTallyEnable is a request to turn on/off the tally light functionality.

This is a global configuration to enable/disable the functionality. To light
up the tally light, a tally GPI also have to be pulled or the AWTallySet
command used.

```
type AWTallyEnable struct {
    TallyEnable Toggle
}
```
#### func (*AWTallyEnable) Acceptable
`func (a *AWTallyEnable) Acceptable() bool`
#### func (*AWTallyEnable) Response
`func (a *AWTallyEnable) Response() AWResponse`
### type AWTallyEnableQuery
AWTallyEnableQuery is a request to query the current tally configuration

`type AWTallyEnableQuery struct{}`
#### func (*AWTallyEnableQuery) Acceptable
`func (a *AWTallyEnableQuery) Acceptable() bool`
#### func (*AWTallyEnableQuery) Response
`func (a *AWTallyEnableQuery) Response() AWResponse`
### type AWTallyQuery
AWTallyQuery is a request to query the current tally light status

`type AWTallyQuery struct{}`
#### func (*AWTallyQuery) Acceptable
`func (a *AWTallyQuery) Acceptable() bool`
#### func (*AWTallyQuery) Response
`func (a *AWTallyQuery) Response() AWResponse`
### type AWTallySet
AWTallySet is a request to turn on/off the tally light
```
type AWTallySet struct {
    TallyLight Toggle
}
```
#### func (*AWTallySet) Acceptable
`func (a *AWTallySet) Acceptable() bool`
#### func (*AWTallySet) Response
`func (a *AWTallySet) Response() AWResponse`
### type AWTilt
AWTilt commands a continuous tilt movement.
See ContinuousSpeed for details. To coordinate Pan and Tilt movements,
prefer AWPanTilt instead.
```
type AWTilt struct {
    Tilt ContinuousSpeed
}
```
#### func (*AWTilt) Acceptable
`func (a *AWTilt) Acceptable() bool`
#### func (*AWTilt) Response
`func (a *AWTilt) Response() AWResponse`
### type AWTitle

```
type AWTitle struct {
    Title string
}
```
### type AWUnknownRequest
AWUknownRequest is a placeholder implementation for AWRequest.

Used when a request is not recognized by this library. It is not possible to
understand the meaning of such requests. Their intended use is proxying or to
be replied with AWErrUnsupported.
```
type AWUnknownRequest struct {
    // contains filtered or unexported fields
}
```
#### func (*AWUnknownRequest) Acceptable
`func (a *AWUnknownRequest) Acceptable() bool`
#### func (*AWUnknownRequest) Response
`func (a *AWUnknownRequest) Response() AWResponse`
### type AWUnknownResponse
AWUknownResponse is a placeholder implementation for AWResponse.

Used when a non-error response is not recognized by this library. It is not
possible to understand the meaning of such replies. They are intended for
proxying only.
```
type AWUnknownResponse struct {
    // contains filtered or unexported fields
}
```
### type AWWirelessRemote
AWWirelessRemote controls the status of remote controller functionality
```
type AWWirelessRemote struct {
    RemoteEnable Toggle
}
```
#### func (*AWWirelessRemote) Acceptable
`func (a *AWWirelessRemote) Acceptable() bool`
#### func (*AWWirelessRemote) Response
`func (a *AWWirelessRemote) Response() AWResponse`
### type AWWirelessRemoteID
AWWirelessRemoteID configures the number of the camera on the remote
```
type AWWirelessRemoteID struct {
    RemoteID WirelessRemoteID
}
```
#### func (*AWWirelessRemoteID) Acceptable
`func (a *AWWirelessRemoteID) Acceptable() bool`
#### func (*AWWirelessRemoteID) Response
`func (a *AWWirelessRemoteID) Response() AWResponse`
### type AWWirelessRemoteIDQuery
AWWirelessRemoteIDQuery queries the current wireless remote ID

`type AWWirelessRemoteIDQuery struct{}`
#### func (*AWWirelessRemoteIDQuery) Acceptable
`func (a *AWWirelessRemoteIDQuery) Acceptable() bool`
#### func (*AWWirelessRemoteIDQuery) Response
`func (a *AWWirelessRemoteIDQuery) Response() AWResponse`
### type AWWirelessRemoteQuery
AWWirelessRemoteQuery queries the current wireless remote status

`type AWWirelessRemoteQuery struct{}`
#### func (*AWWirelessRemoteQuery) Acceptable
`func (a *AWWirelessRemoteQuery) Acceptable() bool`
#### func (*AWWirelessRemoteQuery) Response
`func (a *AWWirelessRemoteQuery) Response() AWResponse`
### type AWZoom
AWZoom commands a continuous zoom movement with a given speed.
```
type AWZoom struct {
    Zoom ContinuousSpeed
}
```
#### func (*AWZoom) Acceptable
`func (a *AWZoom) Acceptable() bool`
#### func (*AWZoom) Response
`func (a *AWZoom) Response() AWResponse`
### type AWZoomQuery
AWZoomQuery is a request for the current zoom position.

`type AWZoomQuery struct{}`
#### func (*AWZoomQuery) Acceptable
`func (a *AWZoomQuery) Acceptable() bool`
#### func (*AWZoomQuery) Response
`func (a *AWZoomQuery) Response() AWResponse`
### type AWZoomQueryAltenate
AWZoomQueryAltenate requests informationabout the current zoom level.

This is functionally equivalent to an AWZoomQuery request, but it is sent as
a different command to the camera. Yields AWZoomResponseAlternate instead of
AWZoomTo.

`type AWZoomQueryAltenate struct{}`
#### func (*AWZoomQueryAltenate) Acceptable
`func (a *AWZoomQueryAltenate) Acceptable() bool`
#### func (*AWZoomQueryAltenate) Response
`func (a *AWZoomQueryAltenate) Response() AWResponse`
### type AWZoomResponseAlternate
AWZoomResponseAlternate is the answer to AWZoomQuery requests

This response is functionally equivalent to an AWZoomTo response, but has
different on-wire format. This is yielded by AWZoomQueryAlternate and
```
type AWZoomResponseAlternate struct {
    Zoom ScaleUnit
}
```
### type AWZoomTo
AWZoomTo commands a zooms to a specific position on the scale
```
type AWZoomTo struct {
    Zoom ScaleUnit
}
```
#### func (*AWZoomTo) Acceptable
`func (a *AWZoomTo) Acceptable() bool`
#### func (*AWZoomTo) Response
`func (a *AWZoomTo) Response() AWResponse`
### type Bits128
Bits128 is effectively a uint128 for binary masks
```
type Bits128 struct {
    Lo uint64
    Hi uint64
}
```
#### func (Bits128) Clear
`func (b Bits128) Clear(i uint8) Bits128`
#### func (Bits128) Diff
`func (b Bits128) Diff(g Bits128) Bits128`
#### func (Bits128) Has
`func (b Bits128) Has(i uint8) bool`
#### func (Bits128) Intersection
`func (b Bits128) Intersection(g Bits128) Bits128`
#### func (Bits128) Invert
`func (b Bits128) Invert() Bits128`
#### func (Bits128) Set
`func (b Bits128) Set(i uint8) Bits128`
#### func (Bits128) ShiftLeft
`func (b Bits128) ShiftLeft(n uint8) Bits128`
#### func (Bits128) ShiftRight
`func (b Bits128) ShiftRight(n uint8) Bits128`
#### func (Bits128) Union
`func (b Bits128) Union(g Bits128) Bits128`
### type Bits64
Bits64 is uint64 for binary masks

`type Bits64 uint64`
#### func (Bits64) Clear
`func (b Bits64) Clear(i uint8) Bits64`
#### func (Bits64) Diff
`func (b Bits64) Diff(g Bits64) Bits64`
#### func (Bits64) Has
`func (b Bits64) Has(i uint8) bool`
#### func (Bits64) Intersection
`func (b Bits64) Intersection(g Bits64) Bits64`
#### func (Bits64) Invert
`func (b Bits64) Invert() Bits64`
#### func (Bits64) Set
`func (b Bits64) Set(i uint8) Bits64`
#### func (Bits64) ShiftLeft
`func (b Bits64) ShiftLeft(n uint8) Bits64`
#### func (Bits64) ShiftRight
`func (b Bits64) ShiftRight(n uint8) Bits64`
#### func (Bits64) Union
`func (b Bits64) Union(g Bits64) Bits64`
### type CameraClient
CameraClient represent a remote camera to be controlled via the AW protocol
```
type CameraClient struct {
    // Remote is the IP address and port of the remote camera
    // If the port is 0, the default port 80 is used.
    Remote netip.AddrPort
    // Http is the HTTP client to use for requests
    //
    // Some variables are adjusted for Panasonic protocol unless explicitly set
    // before the first request is sent.
    // CheckRedirects is set func(...) error { return http.ErrUseLastResponse }
    // Timeout is set to 3 seconds
    Http http.Client
    // contains filtered or unexported fields
}
```
#### func (*CameraClient) AWBatch
`func (c *CameraClient) AWBatch() ([]AWResponse, error)`

AWBatch returns the command responses available at the camdata.html page.

#### func (*CameraClient) AWCommand
`func (c *CameraClient) AWCommand(req AWRequest) (AWResponse, error)`

AWCommand sends the passed AWRequest to the camera

AW protocol error responses are returned as errors, not AWResponse objects.

#### func (*CameraClient) Listener
`func (c *CameraClient) Listener() (*NotifyListener, error)`

Listener returns a listener for the AW notification protocol

The returned listener already has an open a TCP listening port and ready
to accept notifications.

### type CameraServer
CameraServer is an http.Handler that implements an endpoint for AW protocol.

This can be used to receive AW protocol commands from a remote panel acting
as a camera. This handler should be registered for the routes of:
- /cgi-bin/aw_ptz
- /cgi-bin/aw_cam
- /cgi-bin/event
- /cgi-bin/man_session
- /live/camdata.html

The user should provide the AWHandler which will be called to handle received
requests. Camera implements AWHandler.

Notification subscribers are maintained automatically, but it is the task of
the user to send out notifications. See the NotifyForward function to forward
notifications from a Camera.
```
type CameraServer struct {
    AWHandler AWHandler
    Notify    NotifyServer
    // contains filtered or unexported fields
}
```
#### func (*CameraServer) ServeHTTP
`func (c *CameraServer) ServeHTTP(w http.ResponseWriter, r *http.Request)`

ServeHTTP implements the http.Handler interface

### type CenteredScale
CenteredScale is an arbitrary scale with a middle default. Valid values are
between -100 and +100.

`type CenteredScale int`
#### func (CenteredScale) Acceptable
`func (c CenteredScale) Acceptable() bool`

### type ContinuousSpeed
ContinuousSpeed is an arbitrary speed value for a continuous movement

Zero value commands a stop
Negative values move leftwards or downwards
Positive values move rightwards or upwards
Directions respect the actual AWInstall configuration
Maximum values are +/- 49, values outside the range cause ErrUnacceptable

`type ContinuousSpeed int`
#### func (ContinuousSpeed) Acceptable
`func (c ContinuousSpeed) Acceptable() bool`
### type HealthCode
`type HealthCode int``const HealthOk HealthCode = 0x00`
#### func (HealthCode) Problem
`func (h HealthCode) Problem() bool`

Problem decides if the health code indicates an issue or if it's fine :-)

### type HighSpeedUnit
HighSpeedUnit is a higher-resolution unit of motion speed.

A Zero value is the factory-default value of approx 780.
A HighSpeedUnit of 1 is equivalent to a SpeedUnit of 1.
A HighSpeedUnit of 780 is equivalent to a SpeedUnit of 30.

SpeedTable also applies to HighSpeedUnit, but it is provided separately.
Mapping between HighSpeedUnit and SpeedUnit is a lossy conversion.

TODO(zsh): Support timing-based HighSpeedUnit values for AW-UE150 cameras

`type HighSpeedUnit int`
#### func (HighSpeedUnit) Acceptable
`func (s HighSpeedUnit) Acceptable() bool`
### type InstallSwitch
InstallSwitch represents the installation position of the camera
```
type InstallSwitch int``const (
    DesktopPosition InstallSwitch = 0 // standing on base
    HangingPosition InstallSwitch = 1 // hanging from base
)
```
### type LimitedScaleUnit
LimitedScaleUnit represents a scale unit on a specific range.

Zero value is an unacceptable value.
A value of 1 is the near-and (closed) 99 is the far-end (open)
Values outside the range 1 to 99 cause ErrUnacceptable

`type LimitedScaleUnit int`

#### func (LimitedScaleUnit) Acceptable
`func (c LimitedScaleUnit) Acceptable() bool`
### type MoveUnit
MoveUnit represents the unit of pan or tilt movement for the camera.

Following the go convention zero-value is the home. One degree rotation is
approx 121.35 units. Sign of displacement follows right-hand convention
(right:+ left:-) of the viewer when the camera is in DesktopPosition.
`type MoveUnit int`
#### func (MoveUnit) Acceptable
`func (m MoveUnit) Acceptable() bool`
### type NDFilter

`type NDFilter int`

```
const (
    NDFilterNone NDFilter = iota
    NDFilter1_4
    NDFilter1_16
    NDFilter1_64
)
```
#### func (NDFilter) Acceptable
`func (n NDFilter) Acceptable() bool`
### type NotifyCounter
NotifyCounter is a 16-bit unsigned thread-safe counter for keeping track of
notification packet numbers.

Implementation uses atomic.Uint32 as there's no atomic.Uint16. Applications
should never access the underlying value directly.

`type NotifyCounter atomic.Uint32`

#### func (*NotifyCounter) Load
`func (c *NotifyCounter) Load() uint16`

Load returns the counter value of the last notification packet

### type NotifyListener
NotifyListener is the listener object for the AW notification protocol
Use the CameraRemote.NotificationListener() method to obtain a new instance.
```
type NotifyListener struct {
    // contains filtered or unexported fields
}
```
#### func (*NotifyListener) Accept
`func (l *NotifyListener) Accept() (AWResponse, error)`

Accept blocks until the next notification is received and returns it.

If Start() has not been called, this function will call it automatically
once. This does not include handling network issues or reconnections. It is
the responsibility of the caller to re-call Start() if expected notifications
are not received.

#### func (*NotifyListener) Addr
`func (l *NotifyListener) Addr() netip.AddrPort`

Addr returns the local address where this listener awaits notifications

#### func (*NotifyListener) Close
`func (l *NotifyListener) Close() error`

Close closes the listener.

Any currently blocked Accept() calls will be unblocked and return an error.
Stop() will be called automatically before closing.

#### func (*NotifyListener) SetDeadline
`func (l *NotifyListener) SetDeadline(t time.Time) error`

SetDeadline sets the deadline for Accept to return by.

#### func (*NotifyListener) Start
`func (l *NotifyListener) Start() error`

Start requests the camera to start sending notifications

#### func (*NotifyListener) Stop
`func (l *NotifyListener) Stop() error`

Stop requests the camera to stop sending notifications

### type NotifyServer
NotifyServer is a thread-safe locked list of NotifySessions
```
type NotifyServer struct {
    // contains filtered or unexported fields
}
```
#### func (*NotifyServer) Add
`func (l *NotifyServer) Add(peer netip.AddrPort)`

Add adds a new peer to the session list

#### func (*NotifyServer) Len
`func (l *NotifyServer) Len() int`

Len returns the number of active sessions

#### func (*NotifyServer) Remove
`func (l *NotifyServer) Remove(peer netip.AddrPort)`

Remove removes a peer from the session list

#### func (*NotifyServer) SendAll
`func (l *NotifyServer) SendAll(res AWResponse)`

SendAll sends a notification to all active sessions.

Sessions which have observed 3 or more errors (equal to one dropped message)
are automatically removed from the active sessions list.

### type NotifySession
NotifySession is the metadata for the session

Peer must not be modified after creation. Counter and Errors must be accessed
atomically. NotifySession contains unexported autodiscovered metadata.

Use NewNotifySession to create a NotifySession with autodiscovery.
```
type NotifySession struct {
    Peer netip.AddrPort    Counter NotifyCounter
    Errors  atomic.Int32
    // contains filtered or unexported fields
}
```
#### func NewNotifySession
`func NewNotifySession(peer netip.AddrPort) *NotifySession`

NewNotifySession creates a new NotifySession with autodiscovered metadata.
#### func (*NotifySession) Send
`func (s *NotifySession) Send(res AWResponse) error`

Send sends a notification packet to the session.

It retries up to 3 times and returns the error of the last try.

### type Offset

`type Offset int`
#### func (Offset) Acceptable
`func (f Offset) Acceptable() bool`
#### func (Offset) Cut
`func (o Offset) Cut(b Bits128) Bits64`

Cut returns the part of the full bitmask representable on this offset.

#### func (Offset) Expand

`func (o Offset) Expand(b Bits64) Bits128`

Expand converts a partial ofsetted bitmask into a full-sized mask.

All bits non-representable on the offset will be zero.

#### func (Offset) Mask

`func (o Offset) Mask() Bits128`
Mask returns a bitmask of the bits represented on the given preset offset.

This function helps to determine the bits valid inside an AWPresetEntries

### type PowerSwitch
PowerSwitch represent the status of the virtual power switch

`type PowerSwitch byte`

```const (
    PowerStandby       PowerSwitch = '0'
    PowerOn            PowerSwitch = '1'
    PowerTransitioning PowerSwitch = '3'
)
```
### type Preset
Preset is a camera-stored preset number

The camera has 100 presets, numbered 0-99. Values outside of that range will
be capped to the nearest valid value (0 or 99).
`type Preset int`
#### func (Preset) Acceptable
`func (p Preset) Acceptable() bool`
#### func (Preset) Offset
`func (p Preset) Offset() Offset`

Offset returns the Offset capable of representing this Preset.

This function helps to determine the offset to use in AWPresetEntries

### type ScaleUnit
ScaleUnit indicates a position on a preset scale

Zero is the "near-end" of the range: as near-focus, wide-angle, closed-iris
4095 is the "far-end" of the range: as far-focus, tele-angle, open-iris
`type ScaleUnit int`
#### func (ScaleUnit) Acceptable
`func (s ScaleUnit) Acceptable() bool`
### type SpeedTable
SpeedTable is the lookup table used by SpeedUnit

`type SpeedTable int`

```
const (
    // Values are offset by one to Panasonic definition, to allow for default
    DefaultSpeed SpeedTable = 0
    SlowSpeed    SpeedTable = 1
    MedSpeed     SpeedTable = 2
    FastSpeed    SpeedTable = 3
)
```
#### func (SpeedTable) Acceptable
`func (t SpeedTable) Acceptable() bool`
### type SpeedUnit
SpeedUnit is the arbitrary unit of speed for Panasonic cameras.

Speed is a value between 1 and 30, the higher the quicker.
Zero Speed chooses the factory default speed of 10.
Table is a firmware-defined lookup table for interpreting the speed value.
The Zero table chooses the factory default FastTable
```
type SpeedUnit struct {
    Speed int
    Table SpeedTable
}
```
#### func (SpeedUnit) Acceptable
`func (s SpeedUnit) Acceptable() bool`
### type SystemError
SystemError is an error condition outside of the Panasonic protocol
```
type SystemError struct {
    // contains filtered or unexported fields
}
```
#### func (*SystemError) Error
`func (e *SystemError) Error() string`
#### func (*SystemError) Unwrap
`func (e *SystemError) Unwrap() error`
### type Toggle
Toggle is a boolean on/off value which also have invalid values
`type Toggle int`

```
const (
    Off Toggle = 0
    On  Toggle = 1
)
```
#### func (Toggle) Acceptable
`func (t Toggle) Acceptable() bool`
### type WirelessRemoteID

`type WirelessRemoteID int`
#### func (WirelessRemoteID) Acceptable
`func (w WirelessRemoteID) Acceptable() bool`