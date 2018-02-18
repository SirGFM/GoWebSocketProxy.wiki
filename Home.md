Welcome to the GoWebSocketProxy wiki!

## Writing you own WebSocket server

A WebSocket server must implement the interface `websocker.Server`. That
interface allows the server "executor" to give control back to the custom,
user-supplied, server.

A simple echo server could be implemented as follows:

```go
package somePackage

import (
    "fmt"
    "github.com/SirGFM/GoWebSocketProxy/websocket"
    "math/rand"
    "net"
)

type EchoServer struct{
    // Store the connection to the client
    conn net.Conn
    // Value that identifies this connection to the client
    uid  string
}

// Stores the connection (so we may echo the message) and create a unique
// identifier.
func (*EchoServer) Clone(conn net.Conn) (websocket.Server, error) {
    uid := make([]byte, 8)
    if _, err := rand.Read(uid); err != nil {
        return nil, err
    }

    ret := &EchoServer{
        conn: conn,
        uid:  fmt.Sprintf("%#x - ", uid),
    }

    return ret, nil
}

// Echo the message back, prepending the connection identifier
func (es *EchoServer) Do(msg []byte, offset int) error {
    var payload []byte

    payload = append(payload, es.uid...)
    // Skip the first 'offset' bytes, which contain the received WebSocket frame
    payload = append(payload, msg[offset:]...)

    // Wrap the message into a WebSocket frame
    data := websocket.WrapFrame(websocket.TextFrame, payload, nil)
    _, err := es.conn.Write(data)
    return err
}

// No clean-up needed
func (*EchoServer) Cleanup() {
}
```

* `Clone(conn net.Conn) websocket.Server`

    This function is used by `websocket.Context.Run()` to create a unique
    instance of the server for each connecting client. If the server won't
    message the client back, and if it has no per-client data, there's no need
    to return a new instance.

* `Do(msg []byte, offset int) error`

    Called by the server whenever it receives a new message from a client. `msg`
    contains the entire WebSocket frame, with the payload data being located on
    `msg[offset:]`.

* `Cleanup()`

    Called when the connection to client gets closed. Can be used to release any
    resource (or anything).


Then, to start a server, an instance of that custom server must be supplied to
a `websocket.Context`, which keeps listening on the supplied address. E.g.:

```go
package somePackage

import (
    "github.com/SirGFM/GoWebSocketProxy/websocket"
)

func RunServer() {
    // This configures a WebSocket server that will only accept connections to:
    //    "ws://localhost:60000/wsServer"
    ctx := websocket.NewContext("localhost", "/wsServer", 60000)
    defer ctx.Close()

    // Store a template of the server on the server and starts the listener
    err := ctx.Setup(&EchoServer{})
    if err != nil {
        panic(err.Error())
    }

    // Blocks while running the server
    ctx.Run(nil)
}
```

To maintain control of the server `ctx.Run()` may be called as a goroutine.
The caller may eventually call `ctx.Close()` to cleanly stop the server.

Also, to monitor errors on connections, a `chan error` may be supplied to
`ctx.Run()`. Whenever an error happens on a connection with a client, the error
will be redirected through that channel. The server will send `nil` to this
channel when it stops running.

To see a full implementation, have a look at the repository's `main.go` (which
cleanly handles keyboard interrupts and prints error messages from clients) and
`proxy/`, since that has to maintain some state per-client and also has to
release some resources when a client closes its connection.
