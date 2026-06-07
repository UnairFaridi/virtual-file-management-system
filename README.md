# VFMS — Virtual File Management System

VFMS (Virtual File Management System) is a user-space disk simulation project developed in C using GTK-3 and POSIX Threads. The system demonstrates core Operating System concepts such as memory block allocation, file CRUD operations, authentication, multithing, and virtual storage management through a graphical desktop interface.

## Features

- Secure Login Authentication System
- Virtual File Storage Simulation
- CRUD File Operations
  - Create
  - Read
  - Update
  - Delete
- Block Allocation Tracking
- POSIX Thread-Based Concurrent Search
- GTK-3 Graphical User Interface
- Recycle Bin Recovery System
- User-Space Safe Execution Environment

---

## Technologies Used

- **Programming Language:** C
- **GUI Framework:** GTK+ 3
- **Multithreading:** POSIX Threads (`pthread`)
- **Compiler:** GCC
- **Platform:** Ubuntu 24.04 LTS

---

## System Architecture

The project is divided into two major modules:

### 1. Authentication Module (`vfms_gui`)
- Handles username/password verification
- Launches the dashboard after successful authentication

### 2. Dashboard Module (`vfms_dashboard`)
- Manages virtual memory blocks
- Handles file operations
- Executes threaded search operations
- Maintains recycle bin functionality

---

## Core Functionalities

### Virtual Memory Allocation
The system simulates disk block allocation using custom in-memory structures.

### Threaded Search Engine
Search operations are executed in background threads using POSIX Threads to prevent GUI freezing during large searches.

### Recycle Bin
Deleted files are moved into a local `RecycleBin/` directory instead of being permanently removed.
