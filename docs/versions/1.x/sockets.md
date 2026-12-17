---
title: Sockets
description: Unix, TCP and UDP sockets with TLS in MatchBox, through socketNew(), with the same API and behavior as BoxLang.
---

`socketNew()` gives unix, TCP and UDP sockets one fluent API, with TLS for TCP. It is the same function, with the same behavior, as in BoxLang on the JVM, so a script runs on both. The two runtimes run the same conformance scripts.

```boxlang
// a server: one line in, one line out
listener = socketNew( "tcp" ).bind( "127.0.0.1", 8080 ).listen();
client = listener.accept( 5000 );
client.writeLine( "echo: " & client.readLine( 5000 ) );
client.close();
listener.close();
```

```boxlang
// a client
socket = socketNew( "tcp" ).connect( "127.0.0.1", 8080 );
println( socket.writeLine( "ping" ).readLine( 5000 ) );
socket.close();
```

Setup methods and writes return the socket, so calls chain.

Sockets are in the `bif-socket` feature, which is on by default. They are not available in browser (WebAssembly) or ESP32 builds.

## Create a socket

`socketNew( type, [options] )`, or `socketNew( { type: ..., ...options } )`. These are the same socket:

```boxlang
socketNew( "tcp", { tls: true, timeout: 5000 } );
socketNew( { type: "tcp", tls: true, timeout: 5000 } );
```

| Option | Meaning |
| :--- | :--- |
| `type` | `tcp`, `unix` or `udp`. |
| `tls` | `tcp` only: `true`, or a struct. See [TLS](#tls). |
| `charset` | The charset of text reads and writes. Default `UTF-8`. |
| `timeout` | The default wait of a call in milliseconds. `0` waits for ever. |

An unknown option throws a `BoxSocketException`.

## Methods

| Method | What it does |
| :--- | :--- |
| `bind( path )`, `bind( [host], port )` | Sets the address. Port `0` picks a free port. |
| `listen( [backlog] )` | Starts a stream server. |
| `connect( path )`, `connect( host, port )` | Connects a stream client. |
| `accept( [timeoutMs] )` | Waits for a client and returns its socket. |
| `readLine( [timeoutMs] )` | Reads a line. Returns `null` at the end of the stream. |
| `read( maxBytes, [timeoutMs] )` | Reads up to `maxBytes` as binary. Returns `null` at the end of the stream. |
| `write( data )`, `writeLine( text )` | Writes a string or binary data. |
| `send( data, host, port )`, `receive( [maxBytes], [timeoutMs] )` | UDP. `receive()` returns `{ data, address: { host, port } }`. |
| `startTls( [options] )` | Upgrades a connected TCP socket to TLS. |
| `timeout( ms )`, `mode( "0600" )` | `timeout()` sets the default wait. `mode()` sets the permissions of a unix socket file. |
| `isOpen()`, `isConnected()`, `isListening()`, `isEncrypted()`, `type()`, `address()`, `remoteAddress()` | State. |
| `close()` | Closes the socket, and ends a call that waits on it in another thread. |

A call in the wrong state throws a `BoxSocketException`. A wait that ran out throws a `BoxSocketTimeoutException` and leaves the socket usable.

## A server that serves many clients

Each waiting call lets the other fibers run, so a future per client works as it does on the JVM:

```boxlang
listener = socketNew( "tcp" ).bind( "127.0.0.1", 8080 ).listen();

function serve( client ) {
    return asyncRun( () => {
        var line = client.readLine( 5000 );
        while ( !isNull( line ) ) {
            client.writeLine( "echo: " & line );
            line = client.readLine( 5000 );
        }
        client.close();
    } );
}

while ( listener.isOpen() ) {
    try {
        serve( listener.accept() );
    } catch ( BoxSocketException e ) {
        break;
    }
}
```

`listener.close()` from another fiber ends the blocked `accept()`.

## Unix sockets

```boxlang
bus = socketNew( "unix" ).bind( "/tmp/app/events.sock" ).mode( "0600" ).listen();
client = socketNew( "unix" ).connect( "/tmp/app/events.sock" );
```

Unix sockets work on Linux and macOS. On Windows they throw a `BoxSocketException`. Closing a listening unix socket removes its file.

## UDP

```boxlang
receiver = socketNew( "udp" ).bind( "127.0.0.1", 9000 );
socketNew( "udp" ).send( "ping", "127.0.0.1", 9000 );

message = receiver.receive( 1024, 2000 );
println( toString( message.data ) );
receiver.send( "pong", message.address.host, message.address.port );
```

## TLS

A TLS client checks the certificate chain and the host name, so a connection to the wrong server fails.

```boxlang
// a client that trusts a private certificate authority
client = socketNew( "tcp", { tls: { trust: "/certs/ca.pem" } } ).connect( "db.internal", 5433 );
```

| `tls` key | Meaning |
| :--- | :--- |
| `verify` | `false` accepts any certificate. Default `true`. Use it only for tests. |
| `trust` | A PEM file with extra certificate authorities. |
| `clientCert`, `clientCertPassword` | A PKCS12 file with a certificate and private key, the same names as `http()`. |
| `serverName` | The name that is checked and sent as SNI, instead of the host. |
| `clientAuth` | `"required"` on a server asks for a client certificate. |

A server presents a PKCS12 identity, and can ask for client certificates:

```boxlang
server = socketNew( { type: "tcp", tls: {
    clientCert: "/certs/server.p12",
    clientCertPassword: "secret",
    trust: "/certs/clients-ca.pem",
    clientAuth: "required"
} } ).bind( "0.0.0.0", 8443 ).listen();
```

`startTls()` upgrades a connection that started in plain text:

```boxlang
mail = socketNew( "tcp" ).connect( "smtp.example.com", 587 );
mail.readLine();
mail.writeLine( "STARTTLS" );
mail.readLine();
mail.startTls( { trust: "/certs/ca.pem" } );
println( mail.isEncrypted() );
```

`startTls()` throws when received bytes are still unread, because they were not encrypted.

MatchBox uses `rustls` (TLS 1.2 and 1.3), the system trust store with the bundled Mozilla roots as a fallback, and PKCS12 identities.

## Handlers

A socket can call functions instead of waiting. Handlers run on a fiber of their own, one call at a time and in order for each socket, so while a handler runs only that socket waits.

```boxlang
// a server: the function runs once for each client
listener = socketNew( "tcp" ).bind( "127.0.0.1", 8080 ).listen( ( client ) => {
    client.onLine( ( line, socket ) => socket.writeLine( "echo: " & line ) );
} );

// a device: lines it sends on its own
device = socketNew( "tcp" ).connect( "10.0.0.7", 9100 );
device.onError( ( error, socket ) => println( error.message ) )
      .onClose( ( socket ) => println( "device closed" ) )
      .onLine( ( line, socket ) => handle( line ) );
```

| Method | Runs |
| :--- | :--- |
| `listen( fn )`, `onAccept( fn )` | For each client of a listening socket, with the client. |
| `onOpen( fn )` | Once, when the loop starts, with the socket. |
| `onLine( fn )`, `onData( fn )`, `onDatagram( fn )` | For each line (string), chunk (binary) or datagram (`{ data, address }`), with the socket as the second argument. |
| `onError( fn )` | For an error in a handler or in the socket, with the error and the socket. |
| `onClose( fn )` | Once, when the socket closes, however it ends. |

- Attaching `onLine`, `onData` or `onDatagram` to a connected socket starts the loop, so attach `onOpen`, `onError` and `onClose` first. A socket delivers lines, bytes or datagrams, not two of them.
- A socket with handlers does not allow `readLine()`, `read()`, `receive()` or `accept()`. `write()` and `send()` still work, also from inside a handler.
- A handler's return value is ignored. To answer, call `write()` or `send()`.
- An error in a handler goes to `onError`, and reading goes on. Without `onError` the error is logged and the socket is closed. A failed read ends the loop.
- Everything is logged to `socket.log`.
- Handlers of different sockets run at the same time, so lock shared variables with a `lock`.

## How waiting works

MatchBox runs every fiber on one OS thread, so a socket call must not block the thread. Sockets are non-blocking: a call that has to wait lets the other fibers (`thread`, `asyncRun()`, scheduled tasks) run, and only the calling fiber waits. A waiting call checks again about once a millisecond.

## More

- [TLS](sockets/tls.md): verification, private CAs, servers, mutual TLS and STARTTLS.
- [Socket reference](sockets/reference.md): every method.
- [Socket errors](sockets/errors.md): the exceptions and what happens to errors in handlers.
- [Socket cookbook](sockets/cookbook.md): complete examples, including lab devices.

## BoxLang on the JVM

The same API is documented in the [BoxLang docs](https://boxlang.ortusbooks.com/boxlang-framework/sockets).
