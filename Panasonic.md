# Panasonic
## AW Protocol
The AW protocol is Panasonic's proprietary protocol for remotely controlling PTZ cameras. The Go API binding for the Panasonic AW protocol provides direct control over camera status, movement, and settings, matching the capabilities of a physical remote panel. It also allows for receiving notifications on camera status and any changes to it.

### AW Protocol Architecture
![Go Binding Camera Architecture](./go_api.png)

### Example Usage

This example demonstrates how to use the Panasonic AW API binding in Go.

```
package main

import (
    "fmt"
    "net/netip"
    "puzzlekraken.com/broadcastkit/panasonic"
)

func main() {
    cam1 := panasonic.CameraClient{
        Remote: netip.MustParseAddrPort("192.0.2.10:80"),
    }

    powerOnCommand := panasonic.AWPower{
        Power: panasonic.PowerOn,
    }

    reply, err := cam1.AWCommand(&powerOnCommand)

    if err != nil {
        panic(err)
    }

    if powerReply, ok := reply.(*panasonic.AWPower); ok {
        fmt.Println(powerReply.Power)
    }
}
```
#### Breaking Down the Example
```
cam1 := panasonic.CameraClient{
        Remote: netip.MustParseAddrPort("192.0.2.10:80"),
    }
```
This code initializes a `CameraClient` from the Panasonic AW API binding to the camera available at `192.0.2.10`. It uses `netip.MustParseAddrPort` to parse the camera's IP address and port. This setup allows the `cam1` client to communicate with the camera for sending commands and receiving responses.

In this API, commands must be created in memory before being sent to the camera. This is different from some other programming paradigms where commands might be executed directly. Here, you define the command structure in memory first, which then gets passed to the client for execution. This approach ensures that all command parameters are set up correctly before communication with the camera occurs.

```
    powerOnCommand := panasonic.AWPower{
        Power: panasonic.PowerOn,
    }
```
This code creates a `powerOnCommand` instance of the `AWPower` type from the Panasonic API binding. It sets the `Power` field to `panasonic.PowerOn`, indicating that the command is intended to power on the camera. This command can then be sent to the camera to change its power state.

`reply, err := cam1.AWCommand(&powerOnCommand)`

This line sends the `powerOnCommand` to the camera using the `AWCommand` method of the `cam1` client and stores the result in `reply`. The `err` variable only captures errors related to sending or receiving the command, such as network issues or connection problems. To detect issues like unsupported commands or invalid operations, you need to check the `reply`, specifically looking for an `AWError`.

```
if err != nil {
        panic(err)
}
```
If an error is found, the program stops and displays the error using panic(err).

```
if powerReply, ok := reply.(*panasonic.AWPower); ok {
        fmt.Println(powerReply.Power)
}
```
This code attempts to cast the reply to an AWPower type and, if successful, prints the power status of the camera.