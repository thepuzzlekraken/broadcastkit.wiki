# Panasonic
The Go API binding for the Panasonic AW protocol allows direct communication with Panasonic AW series cameras. It provides a set of functions to interface with the camera's controls, enabling precise command execution and status retrieval in Go applications.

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