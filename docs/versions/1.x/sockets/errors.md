---
title: Socket errors
description: The exceptions MatchBox sockets throw, what happens to errors inside handlers, and how to handle them.
---

Sockets throw two exception types, the same as BoxLang on the JVM.

| Type | When |
| :--- | :--- |
| `BoxSocketException` | A call in the wrong state, a failed connect, bind, read or write, a closed socket, a TLS failure, a bad option, an unavailable platform. |
| `BoxSocketTimeoutException` | A call that waits ran out of time. |

```boxlang
try {
    line = client.readLine( 2000 );
} catch ( BoxSocketTimeoutException e ) {
    println( "no data for 2 seconds" );
} catch ( BoxSocketException e ) {
    println( "the socket failed: " & e.message );
}
```

On the JVM `BoxSocketException` extends `BoxIOException`. MatchBox matches both socket types by name.

## Common cases

| You did | You get |
| :--- | :--- |
| `socketNew( "carrier-pigeon" )` or an unknown option | `BoxSocketException` |
| `socketNew( "udp", { tls: true } )` | `BoxSocketException`: `tls` is for `tcp` only |
| `listen()` before `bind()`, `accept()` on a socket that does not listen | `BoxSocketException` |
| `readLine()` or `write()` before `connect()` | `BoxSocketException` |
| `connect()` to a port nobody listens on | `BoxSocketException` |
| `bind()` to a port in use | `BoxSocketException` |
| `readLine( 100 )` and nothing arrives | `BoxSocketTimeoutException` |
| `close()` from another fiber while a call waits | the waiting call throws `BoxSocketException` |
| Any call on a closed socket | `BoxSocketException` |
| A certificate that is not trusted or not valid for the host | `BoxSocketException`: the TLS handshake failed |
| `socketNew()` in a browser (WebAssembly) or ESP32 build | `BoxSocketException`: sockets are not available |
| A unix socket on Windows | `BoxSocketException` |
| Too many TCP connects at once (more than 64) | `BoxSocketException` |

## Errors in handlers

An error in a [handler](../sockets.md#handlers) cannot be thrown to your script, because no script is waiting.

| What failed | What happens |
| :--- | :--- |
| A handler threw | The error is written to `socket.log` and passed to `onError( error, socket )`. Reading goes on. |
| A handler threw and there is no `onError` | The error is logged and the socket is closed. |
| A read failed (the connection broke) | The error is logged and passed to `onError`, then the socket is closed and `onClose` runs. |
| `onError` itself threw | The error is logged and the socket is closed. |

A call to `readLine()`, `read()`, `receive()` or `accept()` on a socket that has handlers throws a `BoxSocketException`.

## Patterns

```boxlang
// stop a server loop
while ( server.isOpen() ) {
    try {
        handle( server.accept() );
    } catch ( BoxSocketException e ) {
        break;
    }
}

// always close
client = socketNew( "tcp" ).connect( "127.0.0.1", 8080 );
try {
    client.writeLine( "ping" );
    result = client.readLine( 5000 );
} finally {
    client.close();
}
```
