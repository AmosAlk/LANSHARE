# LANSHARE

A command-line chat for devices on the same local network, written in Go. It sends messages over UDP with no server and no accounts, and uses only the standard library plus a UUID package.

## Features

- Group chat between any number of devices on the LAN
- Private messages with `/pm`
- `/online` shows who is connected, split into active and away (no chat activity for 5 minutes)
- Unique usernames, checked against everyone currently online when you join
- Peers are discovered automatically and the list refreshes every 30 seconds

## Getting started

Requires Go 1.25 or later. All devices must be on the same network, with UDP port 8080 open in the firewall.

```bash
git clone https://github.com/AmosAlk/LANSHARE.git
cd LANSHARE
go build -o lanshare .
./lanshare
```

Run it on two or more devices, pick a username when prompted, and start typing. Only one instance can run per device, since each one listens on port 8080.

## Commands

| Command | Description |
|---------|-------------|
| `/online` | List online users, split into active and away |
| `/pm <user> <message>` | Send a private message to one user |
| `/help` | Show available commands |

Anything else you type is sent to everyone.

## How it works

**Messages.** Every message is a single `Message` struct (`Type`, `Sender`, `SenderID`, `Content`, `AuthTag`) marshalled as JSON and sent as one UDP datagram. The `Type` field separates chat messages, private messages, pings and pongs, so they all share the same format.

**Concurrency.** A listener goroutine receives and handles incoming messages, a second goroutine runs periodic discovery, and the main goroutine reads user input. Shared state (online users, addresses, last activity) is protected with a `sync.RWMutex`.

**Discovery.** To find other users, an instance broadcasts a ping. Each instance that receives it answers with a pong carrying its name and UUID, and the sender collects the replies into its list of online users.

**Private messages.** The listener remembers the IP address each sender was last seen at. `/pm` then sends the message directly to that address instead of broadcasting it.

**Auth tag.** Each message carries a SHA-256 hash of a shared secret and the current minute. Receivers drop messages with a missing or invalid tag, which keeps unrelated UDP traffic on the port out of the chat. A tolerance of one minute allows for small clock differences between devices.

## Limitations

- UDP gives no guarantees, so messages can be lost or arrive out of order.
- Messages are not encrypted. The auth tag filters out stray traffic, but the secret is in the source code, so this is not real security. Use it on trusted networks only.
- Discovery uses broadcast, so it only works within one local network segment.

## Project structure

```
main.go          chat logic, discovery, networking
flagparser.go    small unix-style flag parser
```
