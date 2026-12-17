# Golang Messenger

A small group chat written in Go. A server accepts TCP connections, and every
message sent by one client is delivered to all connected clients, including the
sender. It is a minimal version of what a messenger app does behind the scenes.

## The problem

With plain TCP, a connection links exactly two endpoints. A chat room needs
more than that:

- a client sends one message, and **everybody** receives it;
- clients can join and leave at any time, and the others are told;
- many clients are served at the same time, and one slow client must not block
  the others.

This project solves that with a central server that keeps track of the
connected clients and relays messages between them, using a small text
protocol on top of TCP.

## How it works

### Overview

```
 Client A ──┐                          ┌── Client A
 Client B ──┼──► handleRequest ──► channel ──► broadcast ──┼── Client B
 Client C ──┘   (one goroutine         (one goroutine       └── Client C
                 per client)             for everyone)
```

### Server (`serveur.go`)

The server listens on TCP port **8000** and uses goroutines and a channel so
that all clients share one broadcast path.

1. **Accept loop.** `main` accepts connections. Each new client gets its own
   goroutine running `handleRequest`.
2. **Per-client goroutine (`handleRequest`).** It sends a welcome message,
   then reads lines from its client in a loop and turns each one into an event
   (a client joined, sent a message or left).
3. **Shared channel.** The event is pushed into a channel that **all** client
   goroutines share. These goroutines only *write* to the channel.
4. **Broadcast goroutine (`broadcast`).** A single goroutine reads from the
   channel and keeps the list of connected clients. For each event it
   updates the list (add on join, remove on leave) and then writes the message
   to every connected client.

Because only the broadcast goroutine reads and changes the list of
connections, the list needs no mutex. Goroutines communicate through the
channel instead of sharing memory.

### Client (`client.go`)

The client does two things at once:

- **Main goroutine:** asks for a nickname, registers with the server, then
  reads lines from the keyboard and sends them. Typing `exit` disconnects.
- **Background goroutine (`ecriremessages`):** reads everything the server
  sends, turns it into readable text, and writes it to **`messenger.txt`**.

Messages from other people are written to `messenger.txt`, not to the terminal.
Run `tail -f messenger.txt` in a second terminal to follow the chat.

### Protocol

Messages are lines of text ending in `\n`. Fields are separated by a tab.

| Direction | Message | Meaning |
|---|---|---|
| server → client | `TCCHAT_WELCOME⇥<server name>` | Sent right after connecting |
| client → server | `TCCHAT_REGISTER⇥<nickname>` | Choose a nickname and join |
| client → server | `TCCHAT_MESSAGE⇥<text>` | Send a message to everybody |
| client → server | `TCCHAT_DISCONNECT` | Leave the chat |
| server → clients | `TCCHAT_USERIN⇥<nickname>` | Someone joined |
| server → clients | `TCCHAT_BCAST⇥<nickname>⇥<text>` | A message from someone |
| server → clients | `TCCHAT_USEROUT⇥<nickname>` | Someone left |

Example conversation:

```
server → Alice : TCCHAT_WELCOME    Le chat de TC
Alice  → server: TCCHAT_REGISTER   Alice
server → all   : TCCHAT_USERIN     Alice
Alice  → server: TCCHAT_MESSAGE    Hello everyone
server → all   : TCCHAT_BCAST      Alice    Hello everyone
Alice  → server: TCCHAT_DISCONNECT
server → all   : TCCHAT_USEROUT    Alice
```

The sender also receives its own message back. That works as a delivery
confirmation.

## Getting started

You need Go installed.

**1. Start the server**

```bash
go run serveur.go
```

**2. Set the server address in the client**

The address is hardcoded in `client.go`:

```go
conn, err := net.DialTimeout("tcp", "134.214.202.45:8000", time.Duration(1*time.Second))
```

Replace `134.214.202.45` with your server's IP address. To test on one
machine, use `127.0.0.1`.

**3. Start one or more clients** (each in its own terminal)

```bash
go run client.go
```

Enter a nickname, then type messages. Type `exit` to leave.

**4. Read the chat**

```bash
tail -f messenger.txt
```

Note that all clients started in the same folder write to the same
`messenger.txt`. To test several clients on one machine, start each one in its
own directory.

## Project structure

```
.
├── serveur.go   # server: accepts clients and broadcasts messages
├── client.go    # client: sends messages and logs what it receives
└── README.md
```

## Known limitations

This is a learning project, and I know about these issues:

- **The server stops when one client disconnects abruptly.** Any read error
  calls `os.Exit`, so closing a client's terminal without typing `exit` can shut
  down the whole server.
- **A data race on the per-client message map.** A handler and the broadcast
  goroutine can touch the same map at the same time.
- **Removing a client assumes it is in the list.** If the connection is not
  found, the removal panics.
- **Messages cannot contain tab characters.** The tab is the field separator,
  so anything after a tab is cut off.
- **A new `bufio.Reader` is created for every line,** so data buffered after one
  line can be lost if several messages arrive together.
- **Hardcoded values:** the port, the server IP and the log file name.
- **The client does not print incoming messages** to the terminal. They only go
  to `messenger.txt`.
- No authentication, no encryption, and nicknames are not checked for
  duplicates.

## Ideas for improvement

- Create the `bufio.Reader` once per connection and handle disconnects without
  `os.Exit`.
- Replace the map-in-a-channel with a small `struct{Conn; Message}` event.
- Print incoming messages to the terminal, and take the server address and the
  port as command-line flags.
- Use TLS, and add private messages and a list of connected users.
- Add tests with `net.Pipe`.
