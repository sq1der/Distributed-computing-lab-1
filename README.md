# LAB 1 — Remote Procedure Call (RPC) Implementation & Deployment on AWS EC2

## Course
Distributed Computing — Trimester 8

## Student
Aman Belgibay

---

## Project Description
This lab implements a simple Remote Procedure Call (RPC) system using Python and TCP sockets.  
The system consists of a client and a server running on two separate AWS EC2 instances.

The client sends RPC requests in JSON format, the server executes the requested remote function, and sends the result back to the client.  
The project demonstrates communication reliability, timeout handling, retry logic, and RPC semantics in a distributed environment.

---

## Objectives
- Implement a basic RPC mechanism
- Understand client and server stubs
- Use TCP sockets for communication
- Deploy a distributed system on AWS EC2
- Demonstrate failures and retry behavior
- Analyze RPC semantics (at-least-once)

---

## System Architecture
- **Client Node (EC2)**  
  Sends RPC requests and retries on failure

- **Server Node (EC2)**  
  Receives requests, executes remote functions, and returns responses

- **Transport Layer**  
  TCP sockets

- **Data Serialization**  
  JSON

---

## RPC Message Format

### Request (Client → Server)
```json
{
  "request_id": "unique-request-id",
  "method": "add",
  "params": {
    "a": 5,
    "b": 7
  }
}
```
### Response (Server → Client)
```json
{
  "request_id": "unique-request-id",
  "result": 12,
  "status": "OK"
}

```
---
## Implemented Remote Procedures
- add(a, b) — returns the sum of two numbers
- reverse_string(s) — returns the reversed string
---

## Requirements
- Python 3
- Two AWS EC2 instances (Ubuntu 22.04 recommended)
- TCP port 5000 open in the EC2 Security Group

### Install dependencies (on both EC2 instances)
```bash
sudo apt update
sudo apt install python3 python3-pip -y
```
---

## How to Run the Application

### Step 1 — Run the Server (Server EC2)
```bash
python3 server.py
```
Expected output:
```csharp
[SERVER] Listening on port 5000...
```

### Step 2 — Run the Client (Client EC2)

Edit client.py and set the server IP address:
```python
SERVER_IP = "<SERVER_PUBLIC_OR_PRIVATE_IP>"
```
Run the client:

```bash
python3 client.py
```

Example output:
```csharp
[CLIENT] Attempt 1
[CLIENT] Timeout occurred, retrying...
[CLIENT] Attempt 2
[CLIENT] Response from server: {'request_id': '...', 'result': 12, 'status': 'OK'}
```

---

## Failure Demonstration
### 1. Artificial Server Delay
The server can be modified to respond slowly using:
```python
time.sleep(5)
```
This causes the client to timeout and retry the request.

---
### 2. Dropped Response
The server can intentionally skip sending a response to simulate packet loss.

---
### 3. Firewall Blocking
The server port can be blocked using:
```bash
sudo ufw deny 5000
```
As a result, the client cannot connect and retries the request.

---
## RPC Semantics
This implementation provides at-least-once RPC semantics because:
- The client retries requests when a timeout occurs
- The server does not track processed request IDs
- The same request may be executed multiple times

---
## Project Structure
```
├── server.py   # RPC server implementation
├── client.py   # RPC client with timeout and retry logic
└── README.md   # Project documentation
```
---
## Conclusion
This lab demonstrates the core concepts of RPC-based distributed systems, including remote function invocation, network communication, failure handling, and reliability analysis.
The implementation successfully runs on AWS EC2 and illustrates at-least-once semantics through client-side retries.

---