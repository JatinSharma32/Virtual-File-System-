# Virtual File System (VFS)

## Project Overview

This is a **complete Virtual File System implementation in C** built from scratch using:

- **Linked Lists** for file/directory structure management
- **Dynamic Memory Allocation** for efficient memory usage
- **Custom block allocation system** mimicking real file systems

The project simulates a full file system with **14 core commands** supporting file and directory operations, navigation, and disk management.

### Key Features

- **File Operations**: Create, read, write, delete files
- **Directory Management**: Create, remove, navigate directories
- **Memory Management**: 5000 blocks × 16 bytes = 80KB virtual storage (Customizable)
- **Disk Usage Tracking**: Real-time storage statistics
- **Hierarchical Structure**: Unix-like directory navigation with `/` root

## Available Commands (14 total)

| Command                   | Usage                         | Description |
| ------------------------- | ----------------------------- | ----------- |
| `create <filename>`       | Create a new file             |
| `write <filename> "data"` | Write data to file            |
| `read <filename>`         | Display file contents         |
| `delete <filename>`       | Delete a file                 |
| `mkdir <dirname>`         | Create directory              |
| `rmdir <dirname>`         | Remove empty directory        |
| `ls`                      | List directory contents       |
| `cd <dirname>`            | Change directory              |
| `cd ..`                   | Go to parent directory        |
| `pwd`                     | Show current directory path   |
| `df`                      | Display disk usage statistics |
| `exit`                    | Exit the program              |

## How to Run

### Prerequisites

- GCC compiler
- Windows/Linux/macOS terminal

### Compilation & Execution

```bash
# Compile the program
gcc VirtualFileSystem.c -o vfs

# Run the Virtual File System
./vfs
```

### Example Usage

```bash
$ ./vfs
Compact VFS - ready. Type 'exit' to quit.
/ > mkdir documents
Directory 'documents' created successfully.
/ > cd documents
Moved to documents
documents > create hello.txt
File 'hello.txt' created successfully.
documents > write hello.txt "Hello, Virtual World!"
Data written successfully (size=22 bytes).
documents > read hello.txt
Hello, Virtual World!
documents > ls
hello.txt
documents > pwd
/documents/
documents > df
Total Blocks: 5000
Used Blocks: 2
Free Blocks: 4998
Disk Usage: 0.04%
documents > exit
Memory released. Exiting program...
```

## Project Demo Video

🎥 **[Watch the project demonstration video here]**

<iframe width="560" height="315" src="https://www.youtube.com/embed/QG-6krPhvD4?si=3oHFfivYt3dy4Gyl" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---

**Built with ❤️ in C | From scratch implementation using linked lists and dynamic memory allocation**
