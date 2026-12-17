---
title: Socket TLS
description: TLS for MatchBox TCP sockets: certificate and host name checks, private CAs, client certificates, mutual TLS and STARTTLS.
---

A `tcp` socket speaks TLS when you give it the `tls` option. A TLS client checks the certificate chain **and the host name** by default, so a connection to the wrong server fails instead of leaking data. This is the same behavior as BoxLang on the JVM.

```boxlang
client = socketNew( "tcp", { tls: true } ).connect( "mail.example.com", 993 );
println( client.readLine( 5000 ) );
client.close();
```

`tls` is for `tcp` sockets only. A `udp` or `unix` socket with `tls` throws a `BoxSocketException`. MatchBox uses `rustls` with TLS 1.2 and 1.3.

## The `tls` option

`tls` is `true`, `false` or a struct. An unknown key throws a `BoxSocketException`, so a typo cannot quietly turn verification off. `verify` is read as a BoxLang boolean (`true`, `"yes"` and `1` are true), and any other value throws.

| Key | Default | Meaning |
| :--- | :--- | :--- |
| `verify` | `true` | `false` accepts any certificate. Use it only for tests. |
| `trust` | none | A PEM file with extra certificate authorities. On a server with `clientAuth`, the only authorities trusted for clients. |
| `clientCert` | none | A PKCS12 file with a certificate and private key. A client sends it, a server presents it. |
| `clientCertPassword` | empty | The password of the PKCS12 file. |
| `serverName` | the host | The name the certificate is checked against, and the name sent as SNI. |
| `clientAuth` | `false` | `"required"` on a server asks every client for a certificate. |

## What a client checks

1. The certificate chain ends in a trusted authority: the system trust store (the bundled Mozilla roots when the system has none), plus the `trust` file.
2. The certificate is valid for the host you connected to: a DNS name, or an IP address entry for an IP host.

```boxlang
// a private certificate authority
client = socketNew( "tcp", { tls: { trust: "/certs/ca.pem" } } ).connect( "db.internal", 5433 );

// connecting by IP address, with the name the certificate is for
client = socketNew( "tcp", { tls: { trust: "/certs/ca.pem", serverName: "db.internal" } } ).connect( "10.0.0.7", 5433 );

// no verification: tests only
client = socketNew( "tcp", { tls: { verify: false } } ).connect( "localhost", 8443 );
```

## A TLS server

A server needs an identity: a PKCS12 file with its certificate and private key.

```boxlang
server = socketNew( {
    type: "tcp",
    tls: { clientCert: "/certs/server.p12", clientCertPassword: "secret" }
} ).bind( "0.0.0.0", 8443 ).listen();

client = server.accept( 5000 );
client.writeLine( "echo: " & client.readLine( 5000 ) );
client.close();
```

Without `clientCert`, `listen()` throws. The handshake runs when the accepted socket first reads or writes, and if it fails that call throws while the server goes on accepting.

A test identity:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 30 -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1" -keyout key.pem -out cert.pem
openssl pkcs12 -export -inkey key.pem -in cert.pem -out server.p12 -passout pass:secret
```

## Mutual TLS

The server asks for a client certificate and trusts only the authorities in `trust`:

```boxlang
server = socketNew( { type: "tcp", tls: {
    clientCert: "/certs/server.p12",
    clientCertPassword: "secret",
    trust: "/certs/clients-ca.pem",
    clientAuth: "required"
} } ).bind( "0.0.0.0", 8443 ).listen();

client = socketNew( "tcp", { tls: {
    trust: "/certs/server-ca.pem",
    clientCert: "/certs/client.p12",
    clientCertPassword: "secret"
} } ).connect( "api.internal", 8443 );
```

`clientAuth: "required"` without `trust` throws. With TLS 1.3 a refused client certificate can show up on the first read instead of on `connect()`, so catch around the whole exchange.

## STARTTLS

Some protocols (SMTP, IMAP, PostgreSQL) start in plain text and upgrade the same connection:

```boxlang
mail = socketNew( "tcp" ).connect( "smtp.example.com", 587 );
mail.readLine( 5000 );
mail.writeLine( "EHLO client.example.com" );
mail.writeLine( "STARTTLS" );
mail.readLine( 5000 );

mail.startTls( { trust: "/certs/ca.pem" } );
println( mail.isEncrypted() );
```

- `startTls()` with no argument uses the socket's `tls` option, or `true`.
- A socket from `accept()` upgrades as the **server**, so pass `clientCert`.
- It throws when received bytes are still unread, because they were not encrypted. Read what the peer sent first.
- If the handshake fails, the socket is closed.

## Troubleshooting

| Symptom | Cause |
| :--- | :--- |
| `The TLS handshake failed`, unknown certificate authority | The CA is not trusted. Add it as `trust`. |
| The handshake fails on a host name | The certificate is not valid for the name or IP you used. Fix it, or set `serverName`. |
| `A TLS server needs the tls option clientCert` | `listen()` on a TLS socket without an identity. |
| `Could not read the tls clientCert file` | A wrong path, a wrong password, or a file that is not PKCS12. |
