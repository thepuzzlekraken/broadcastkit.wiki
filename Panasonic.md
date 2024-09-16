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
#### func (*AWAutoFocus) Acceptable
```
func (a *AWAutoFocus) Acceptable() bool
```
#### func (*AWAutoFocus) Response
```
func (a *AWAutoFocus) Response() AWResponse
```
### type AWAutoFocusAlternate
AWAutoFocusAlternate enables or disables the camera autofocus mode

This reques is equivalent to the AWAutoFocus but has a different on-wire representation. Most cameras send both commands to improve compatibility.

```
type AWAutoFocusAlternate struct {
    Enabled Toggle
}
```

#### func (*AWAutoFocusAlternate) Acceptable
```
func (a *AWAutoFocusAlternate) Acceptable() bool
```

#### func (*AWAutoFocusAlternate) Response
```
func (a *AWAutoFocusAlternate) Response() AWResponse
```
### type AWAutoFocusQuery
AWAutoFocusQuery requests information about the current autofocus status.
```
type AWAutoFocusQuery struct{}
```

#### func (*AWAutoFocusQuery) Acceptable
```
func (a *AWAutoFocusQuery) Acceptable() bool
```
#### func (*AWAutoFocusQuery) Response
```
func (a *AWAutoFocusQuery) Response() AWResponse
```
### type AWAutoFocusQueryAlternate
AWAutoFocusQueryAlternate requests the current AWAutoFocusAlternate.
```
type AWAutoFocusQueryAlternate struct{}
```
#### func (*AWAutoFocusQueryAlternate) Acceptable
```
func (a *AWAutoFocusQueryAlternate) Acceptable() bool
```
#### func (*AWAutoFocusQueryAlternate) Response
```
func (a *AWAutoFocusQueryAlternate) Response() AWResponse
```
### type AWAutoIris
AWAutoIris configures the camera automatic iris control
```
type AWAutoIris struct {
    AutoIris Toggle
}
```
#### func (*AWAutoIris) Acceptable
```
func (a *AWAutoIris) Acceptable() bool
```
#### func (*AWAutoIris) Response
```
func (a *AWAutoIris) Response() AWResponse
```
### type AWAutoIrisAlternate
```
type AWAutoIrisAlternate struct {
    Enabled Toggle
}
```
#### func (*AWAutoIrisAlternate) Acceptable
```
func (a *AWAutoIrisAlternate) Acceptable() bool
```
#### func (*AWAutoIrisAlternate) Response
```
func (a *AWAutoIrisAlternate) Response() AWResponse
```
### type AWAutoIrisQuery
### type AWAutoIrisQueryAlternate
### type AWCombinedIrisInfo
### type AWCombinedIrisQuery
### type AWContrastLevel
### type AWContrastLevelQuery
### type AWErrNo
### type AWError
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