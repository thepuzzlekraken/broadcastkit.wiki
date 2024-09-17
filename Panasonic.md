# Panasonic
The Go API binding for the Panasonic AW protocol provides direct control over camera status, movement, and settings, matching the capabilities of a physical remote panel. It also allows for receiving notifications on camera status and any changes to it.

## Go Binding Camera Architecture
![Go Binding Camera Architecture](./go_api.png)

## Example
```
package main

import (
    "fmt"
    "net/netip"

    "puzzlekraken.com/broadcastkit/panasonic"
)

func main() {
    cam1 := panasonic.CameraClient{
        Remote: netip.MustParseAddrPort("192.168.1.10:80"),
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