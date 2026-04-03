# C2 Educational Prototype

A minimal Command & Control prototype for learning how C2 frameworks work internally. Built with Python — a Flask server with a web UI and a polling client agent.

## How It Works

The architecture follows a standard HTTP polling pattern used by most real-world C2 frameworks:

```
┌──────────┐         HTTP (poll every 3s)         ┌──────────┐
│  Client   │ ──────────────────────────────────► │  Server   │
│ (agent)   │ ◄────────────────────────────────── │ (Flask)   │
│           │    task response / no task           │           │
│           │ ──────────────────────────────────► │           │
│           │    result submission                 │     :5000 │
└──────────┘                                      └─────┬─────┘
                                                        │
                                                   Web UI│
                                                        │
                                                  ┌─────▼─────┐
                                                  │  Operator  │
                                                  │ (browser)  │
                                                  └───────────┘
```

1. **Client** starts and registers itself with the server (sends hostname, username, OS info).
2. **Client** enters a loop, polling the server every 3 seconds asking: "Do you have a task for me?"
3. **Operator** opens the server's web UI, sees connected clients, and issues commands.
4. **Server** queues the command. On the client's next poll, the task is delivered.
5. **Client** executes the task locally and submits the result back to the server.
6. **Server** stores the result. The web UI picks it up and displays it.

## Requirements

- Python 3.8+
- pip

## Setup

```bash
# Install dependencies
pip install -r requirements.txt
```

## Running

You need two terminals (or two machines).

### 1. Start the server

```bash
python server.py
```

The server starts on `http://localhost:5000`. Open this URL in your browser to access the operator web UI.

### 2. Start the client

```bash
python client.py
```

The client registers with the server and starts polling. You should see it appear in the web UI sidebar within a few seconds.

**Running on a different machine:** Edit the `SERVER_URL` variable at the top of `client.py` to point to the server's IP address:

```python
SERVER_URL = "http://192.168.1.100:5000"
```

## Using the Web UI

Once a client is connected:

1. **Select a client** — Click a client card in the left sidebar. A green dot means the client is actively polling; grey means it hasn't been seen recently.
2. **Browse files** — Click **"List Files"** to see the client's current directory. Click any folder to navigate into it. Click **"Go Up"** to go to the parent directory.
3. **Download a file** — Click any file in the listing to download it through the server. Alternatively, click **"Download file..."** and type a file path manually.
4. **Navigate** — Click **"CD to path..."** to jump to an absolute or relative path. Click **"PWD"** to display the current working directory.

## Available Commands

| Command    | Description                              |
|------------|------------------------------------------|
| `ls`       | List files and folders in current or given directory |
| `cd`       | Change the client's working directory    |
| `pwd`      | Print the client's current working directory |
| `download` | Retrieve a file from the client (max 50 MB) |

## Project Structure

```
├── server.py          # Flask server + web UI (operator side)
├── client.py          # Polling agent (runs on target machine)
└── requirements.txt   # Python dependencies
```

## Key Concepts Demonstrated

- **HTTP polling** — The client doesn't keep a persistent connection. It periodically makes HTTP requests to check for new tasks. This is how many real C2 frameworks operate because outbound HTTP traffic blends in with normal web browsing.
- **Task queue** — The server holds one pending task per client. When the client polls, it picks up the task and the queue is cleared.
- **Asynchronous results** — The web UI submits a command, then polls a separate endpoint waiting for the result to appear. This decouples the operator from the client's poll timing.
- **Data exfiltration via base64** — File downloads are encoded as base64 inside JSON responses. This is a common technique to tunnel binary data through text-based protocols.
