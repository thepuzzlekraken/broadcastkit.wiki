#Panasonic
## Camera Type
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
### type AWFocusQuery 
### type AWFocusQueryAlternate 
### type AWFocusResponseAlternate
### type AWFocusTo
### type AWHandler
### type AWHealthQuery
### type AWHealthStatus
### type AWInstall
### type AWInstallQuery
### type AWIris
### type AWIrisAlternate
### type AWIrisAlternate2
### type AWIrisQuery
### type AWIrisQueryAlternate
### type AWIrisQueryAlternate2
### type AWIrisTo
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###
###