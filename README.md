# Peer-to-peer file sharing in Java

A networking exercise with a central tracker and independent peers. The tracker keeps a directory of connected peers and their shared files. Peers communicate with each other to transfer a requested file.

## Find the source

The Java packages are inside [the nested project directory](JavaSimpleBitTorrent-Initial/JavaSimpleBitTorrent-Initial/). Start with [TrackerMain](JavaSimpleBitTorrent-Initial/JavaSimpleBitTorrent-Initial/tracker/TrackerMain.java) and [PeerMain](JavaSimpleBitTorrent-Initial/JavaSimpleBitTorrent-Initial/peer/PeerMain.java). The `common` package contains message types, connection helpers and JSON utilities.

## Build

Use JDK 21 and a POSIX shell. From the repository root:

```sh
cd JavaSimpleBitTorrent-Initial/JavaSimpleBitTorrent-Initial
mkdir -p out
javac -proc:none -cp lib/gson-2.13.1.jar -d out $(find common peer tracker -name '*.java')
```

Use just one Gson version on the classpath. The repository includes both 2.8.9 and 2.13.1.

## Local exercise

Use separate terminals in the same nested project directory. Use an isolated development environment with no untrusted peers, and share only a disposable test folder. A loopback connection target does not guarantee that the listeners bind only to loopback.

**Terminal 1** — Start the tracker.

```sh
java -cp out:lib/gson-2.13.1.jar tracker.TrackerMain 8000
```

**Terminal 2** — Register a peer with a sample file.

```sh
mkdir -p demo-peer-a
printf 'Example file\n' > demo-peer-a/example.txt
java -cp out:lib/gson-2.13.1.jar peer.PeerMain 127.0.0.1:8001 127.0.0.1:8000 demo-peer-a
```

**Terminal 3** — Connect a second peer using another port and folder.

```sh
mkdir -p demo-peer-b
java -cp out:lib/gson-2.13.1.jar peer.PeerMain 127.0.0.1:8002 127.0.0.1:8000 demo-peer-b
```

Try `list_peers` on the tracker and `list` on a peer. When the sample file is advertised, try `download example.txt` on the second peer. Use `exit` in the peer terminals before stopping the tracker.

| Console | Commands |
| --- | --- |
| [Tracker](JavaSimpleBitTorrent-Initial/JavaSimpleBitTorrent-Initial/tracker/controllers/TrackerCommands.java) | `list_peers`, `refresh_files`, `list_files <ip>:<port>`, `exit` |
| [Peer](JavaSimpleBitTorrent-Initial/JavaSimpleBitTorrent-Initial/peer/controllers/PeerCommands.java) | `list`, `download <filename>`, `exit` |
