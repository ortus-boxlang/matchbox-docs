---
title: Socket reference
description: Every method of the socket object that socketNew() returns in MatchBox.
---

`socketNew( type, [options] )` returns a socket object. Method names are not case sensitive. See [Sockets](../sockets.md) for how they fit together.

## Setup

These return the socket, so calls chain.

| Method | Types | Purpose |
| :--- | :--- | :--- |
| `bind( path )` | `unix` | Sets the socket file path. |
| `bind( [host], port )` | `tcp`, `udp` | Binds to an address. Port `0` picks a free port. A `udp` socket is ready to receive after this. |
| `listen( [backlog] )` | `tcp`, `unix` | Starts a server. The default backlog is `50`. |
| `connect( path )` | `unix` | Connects a client. |
| `connect( host, port )` | `tcp` | Connects a client. Tries every address the host resolves to. |
| `timeout( ms )` | all | Sets the default wait. `0` waits for ever. |
| `mode( permissions )` | `unix` | The permissions of the socket file, such as `"0600"`. Before `listen()`. |
| `startTls( [options] )` | `tcp` | Upgrades a connected socket to TLS. See [TLS](tls.md). |

## Server and stream I/O

| Method | Returns | Purpose |
| :--- | :--- | :--- |
| `accept( [timeoutMs] )` | socket | Waits for a client. The new socket has the charset, timeout and TLS settings of the server. |
| `readLine( [timeoutMs] )` | string or `null` | The next line without its line ending. `null` at the end of the stream. A partial last line is returned. |
| `read( maxBytes, [timeoutMs] )` | binary or `null` | Up to `maxBytes` bytes that have arrived. `null` at the end of the stream. |
| `write( data )` | the socket | Sends a string (in the socket charset) or binary data. |
| `writeLine( text )` | the socket | Sends `text` and a line feed. |
| `flush()` | the socket | Checks the socket is connected. Writes go out at once. |

A line longer than 16 MB throws.

## UDP

| Method | Returns | Purpose |
| :--- | :--- | :--- |
| `send( data, host, port )` | the socket | Sends one datagram. Binds a free port first when the socket was never bound. |
| `receive( [maxBytes], [timeoutMs] )` | struct | `{ data, address: { host, port } }`. `data` is binary. A longer datagram is cut. The default is `65507`. |

## Handlers

These take a function and return the socket. See [Handlers](../sockets.md#handlers).

| Method | The function is called with |
| :--- | :--- |
| `listen( fn )`, `onAccept( fn )` | The client socket, for each client. |
| `onOpen( fn )` | The socket, once when the loop starts. |
| `onLine( fn )` | The line and the socket, for each line. |
| `onData( fn )` | The bytes and the socket, for each chunk. |
| `onDatagram( fn )` | The datagram struct and the socket, for each datagram. |
| `onError( fn )` | The error and the socket. |
| `onClose( fn )` | The socket, once when it closes. |

## State

| Method | Returns | Purpose |
| :--- | :--- | :--- |
| `isOpen()` | boolean | `false` after `close()`. |
| `isConnected()` | boolean | A connected stream socket, or a `udp` socket that is bound or has sent. |
| `isListening()` | boolean | A server that accepts connections. |
| `isEncrypted()` | boolean | The connection uses TLS. |
| `type()` | string | `unix`, `tcp` or `udp`. |
| `address()` | struct | The local address: `{ host, port }`, or `{ path }` for `unix`. |
| `remoteAddress()` | struct | The other end of a connection. |
| `close()` | | Closes the socket. Safe twice. Ends a call waiting on it in another fiber. A listening `unix` socket removes its file. |

## Timeouts

A timeout argument beats the socket default, `0` means no limit, and a negative one throws. A timeout throws a `BoxSocketTimeoutException` and leaves the socket usable.
