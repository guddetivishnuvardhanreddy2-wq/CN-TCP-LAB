# TCP Client-Server File Transfer System

## 📌 Project Overview
This project implements a TCP-based file transfer system using Python socket programming. It allows a client to send files to a server over a network using the Transmission Control Protocol (TCP).

The server receives the file and stores it in a designated directory. After successful transmission, the server sends a confirmation message to the client.

## 🚀 Features
- TCP socket-based communication.
- Client-to-server file transfer.
- Supports different file types.
- Transfers files in 4096-byte chunks.
- Sends filename and file size before file contents.
- Confirms successful file reception.
- Handles incomplete transfers and connection errors.
- Creates the received_files directory automatically.
- Prevents directory path traversal using filename sanitization.

## 🛠️ Technologies Used
- **Programming Language:** Python
- **Networking:** TCP/IP
- **Library:** socket
- **Additional Libraries:** os, struct

## 📂 Project Structure

```text
TCP-File-Transfer/
│
├── TCP_client.py
├── TCP_server.py
├── received_files/
└── README.md
```

## ⚙️ Requirements
- Python 3.x
- Two terminals (or two computers connected to the same network).
- No external Python packages required.

## ▶️ How to Run

### Step 1: Start the TCP Server
