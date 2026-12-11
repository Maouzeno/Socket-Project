## Project Structure

```text
Socket-Project/
├── main.py                # Entry point: CLI parsing, background threads, UI controller
├── ui_manager.py          # Tkinter GUI wrapper (login dialog + main chat window)
├── config.py              # Network constants (ports, intervals, broadcast address, buffer size)
├── shared_state.py        # Thread-safe shared state dictionaries guarded by state_lock
├── protocol.py            # Wire protocol encoders & UDP HELLO parser
├── udp_discovery.py       # UDP socket setup, broadcaster loop, listener & timeout cleanup
├── tcp_chat.py            # TCP server (tcp_acceptor), per-peer listener, outbound chat
├── tcp_file_transfer.py   # Chunked binary file sender (async) & receiver
└── downloads/             # Auto-created at runtime for received files
```

---

## Requirements

- **Python 3.12+** *(uses nested double quotes inside f-strings in `protocol.py`; no third-party packages required — `socket`, `threading`, `queue`, and `tkinter` are all built-in).*

---

## How to Run

### 1. Interactive Mode (Login Dialog)
```powershell
python main.py
```
Enter your display name (cannot contain `|`) and listening TCP port (default `5000`).

### 2. CLI Mode (Skip Login Dialog)
```powershell
python main.py --name Alice --port 5001
```

Optional flags:
- `--name <str>`: Display username
- `--port <int>`: Listening TCP port (`1–65535`)
- `--udp-port <int>`: UDP discovery port (default: `9999`)
- `--broadcast <ip>`: UDP broadcast address (default: `255.255.255.255`)

Sending files:
    - When chatting with another peer, click "Send File" to choose a file from your directory and send it to your peer.
    - When a peer send a file to you, it will be downloaded in the download automatically. Click "Downloads" to view the directory

## Wire Protocol Summary

| Transport | Format | Purpose |
| :--- | :--- | :--- |
| **UDP** | `HELLO\|<name>\|<tcp_port>\|<status>` | Peer discovery & presence heartbeat |
| **TCP** | `IDENT\|<name>\|<tcp_port>\|` | Persistent chat connection handshake |
| **TCP** | `FILE_IDENT\|<name>\|` | Dedicated file-transfer connection handshake |
| **TCP** | `MSG\|<byte_len>\|<utf8_bytes>` | Length-prefixed chat message |
| **TCP** | `FILE\|<filename>\|<size_in_bytes>\|<bytes>` | Binary file metadata + raw byte stream |
| **TCP** | `BYE\|` | Graceful disconnect signal |