# Distributed Aquarium – C & Java

A distributed aquarium simulation developed using **C and Java**, featuring a multi-client TCP server and a JavaFX graphical interface.

The project was developed as part of the Imperative Programming course at ENSEIRB-MATMECA. Its main objective was to explore network programming, client-server architectures, concurrent processing, and software design.

## Overview

The application simulates an aquarium containing multiple views and fish.

A central server, implemented in C, manages the aquarium and handles simultaneous client connections. Clients communicate with the server through TCP sockets and interact with their aquarium views through a graphical interface developed in JavaFX.

The architecture separates the application into three main components:

- **Model:** Manages aquarium data, fish, their properties, and their states.
- **Controller:** Implements the server, processes commands, and manages client connections.
- **View:** Provides the graphical interface through which users interact with the aquarium.

## Features

### Server – C

- **Multi-client TCP server:** Handles multiple simultaneous client connections.
- **Non-blocking I/O:** Uses `select()` to monitor multiple sockets and standard input.
- **Socket communication:** Implements TCP communication using POSIX socket APIs.
- **Command processing:** Parses and dispatches commands through a command-function mapping.
- **Aquarium management:** Supports loading, displaying, modifying, and saving aquarium configurations.
- **Fish management:** Supports adding, removing, retrieving, and updating fish.
- **Input validation:** Checks command syntax and parameter compatibility.

### Client – Java

- **JavaFX graphical interface:** Displays aquarium views and fish positions.
- **Concurrent processing:** Uses two threads to handle user commands and incoming server messages independently.
- **TCP communication:** Exchanges commands and responses with the C server.
- **Dynamic updates:** Updates the graphical representation based on information received from the server.

### Testing

- Unit tests for aquarium management.
- Tests for linked-list and set operations.
- Tests for command syntax and parameter validation.
- Memory-related checks for data structure operations.

## Architecture

The project follows an MVC-inspired architecture, separating data management, application logic, and graphical presentation.

```text
                  +----------------------+
                  |     JavaFX Client    |
                  |                      |
                  |   AquariumApp.java   |
                  |      Poisson.java    |
                  |      Client.java     |
                  +----------+-----------+
                             |
                             | TCP Sockets
                             |
                  +----------v-----------+
                  |     C TCP Server     |
                  |                      |
                  |   connection_loop.c  |
                  |      command.c       |
                  |    verification.c    |
                  +----------+-----------+
                             |
                  +----------v-----------+
                  |        Model         |
                  |                      |
                  |     aquarium.c       |
                  |       model.c        |
                  |       liste.c        |
                  +----------------------+
```

### Server Architecture

The server uses the `select()` system call to monitor multiple file descriptors simultaneously.

It handles three main types of events:

1. **User input:** Reads and processes commands entered through the server terminal.
2. **New connections:** Accepts incoming TCP client connections.
3. **Client requests:** Receives client messages, processes commands, and sends responses.

This event-driven approach allows the server to handle multiple clients without creating a dedicated thread for each connection.

### Client Architecture

The Java client uses two independent threads:

- **Listener thread:** Continuously listens for messages from the server and updates the graphical interface.
- **Command thread:** Reads user commands, sends them to the server, and processes the responses.

This separation prevents blocking operations in one task from preventing the other from running.

## Communication Protocol

The application uses a command-based TCP communication protocol.

### Server Commands

| Command | Description |
|---|---|
| `load` | Loads an aquarium configuration from a file. |
| `show` | Displays the current aquarium state. |
| `add` | Adds a view or an aquarium element. |
| `del` | Removes an existing view. |
| `save` | Saves the current aquarium state to a file. |

### Client Commands

| Command | Description |
|---|---|
| `hello` | Identifies the client and selects an aquarium view. |
| `addFish` | Adds a fish to the client's view. |
| `status` | Retrieves information about a specific fish. |
| `delFish` | Removes a fish from the client's view. |
| `startFish` | Starts the automatic movement of a fish. |
| `getFishes` | Retrieves the list of fish visible in the client's view. |

## Technologies

| Technology | Usage |
|---|---|
| C | Server implementation and aquarium management |
| Java | Client implementation |
| JavaFX | Graphical user interface |
| TCP/IP | Client-server communication |
| POSIX Sockets | Network communication |
| `select()` | Multi-client event handling |
| POSIX APIs | File descriptors and socket management |
| Make | Build automation |
| Unit Testing | Validation of core components |

## Project Structure

```text
.
├── src/
│   ├── affichage/
│   │   ├── Client.java
│   │   ├── Poisson.java
│   │   └── AquariumApp.java
│   │
│   └── controlleur/
│       ├── aquarium.c
│       ├── aquarium.h
│       ├── command.c
│       ├── command.h
│       ├── connection_loop.c
│       ├── liste.c
│       ├── liste.h
│       ├── model.c
│       ├── model.h
│       ├── verification.c
│       └── verification.h
│
├── test/
│   ├── aquarium_test.c
│   ├── list_test.c
│   └── verification_test.c
│
├── build/
│
├── Makefile
└── README.md
```

## Getting Started

### Prerequisites

The project requires:

- GCC or another compatible C compiler.
- GNU Make.
- Java Development Kit (JDK).
- JavaFX SDK.
- A Linux environment with POSIX socket support.

### Compilation



Compile the C server and Java client using the provided Makefile.

> Check the Makefile for the available build targets and their corresponding commands.

### Execution

Start the C server, then launch the JavaFX client.

Once the server is running, clients can connect to it through TCP and interact with their aquarium views.

The server also provides a terminal interface for managing the aquarium.

## Tests

The project includes several test suites:

- **Aquarium tests:** Validate aquarium initialization, view management, and fish operations.
- **List tests:** Validate the underlying set/list data structure, insertion, deletion, and memory management.
- **Verification tests:** Check command syntax and parameter validity.

---

*Academic project developed at ENSEIRB-MATMECA.*
