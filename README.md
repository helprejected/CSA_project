# CSA_project

This AP Computer Science A project is a Java command-line computer simulator. It uses real files and folders to simulate a disk. You can create, read, edit, delete, and import files. A configuration file sets the disk capacity and the file types that the simulator accepts.

## Run the simulator

Install a Java Development Kit (JDK) that provides `javac` and `java`. Open a terminal in the repository root.

1. Change to the `Main_environment` directory.

   ```sh
   cd Main_environment
   ```

2. Compile the Java source files.

   ```sh
   javac Main.java Computer.java
   ```

3. Start the simulator from `Main_environment`.

   ```sh
   java Main
   ```

4. Enter `help` at the `>` prompt.

The simulator uses paths relative to the working directory. It expects `Disk/` inside `Main_environment/` and `Import/` at the repository root. The terminal labels `Storage` and `Validation` refer to `Disk/` and `Import/`, respectively.

## Try a file import

1. Put a small text file named `demo.md` in the repository's `Import/` folder.
2. Enter `inbox` to see the file and its import status.
3. Enter `check demo.md` to see whether the file passes the import check. The file stays in `Import/`.
4. Enter `import demo.md` to move the file into `Disk/`. The simulator checks the file again before it tries to move it.
5. Enter `read demo.md` to display the file's contents in the terminal.

The import check requires a file in `Import/` with a readable extension. The simulator also checks for a file with the same name in `Disk/`. The total size after import must not exceed the configured capacity.

## Commands

Use the full file name, including its extension. For example, use `create notes.txt`. The built-in help says that the extension is optional for `create`, but the command requires it.

| Command | Action |
| --- | --- |
| `help` | Show the command list. |
| `time` | Show the system's local time. |
| `status` | Show the computer name, power status, disk usage, and file counts. |
| `list` | List the files in `Disk/`. |
| `create <file>` | Create an empty file directly in `Disk/`. |
| `write <file>` | Open an existing writable file in a desktop editor. Save the file in the editor, then press Enter in the terminal to record the modification time. |
| `read <file>` | Print supported text files in the terminal. For other readable types, ask the system to open the file in its associated desktop application. |
| `delete <file>` | Delete a file from `Disk/`. |
| `inbox` | List the files in `Import/` and show which files pass the import check. |
| `check <file>` | Check a file in `Import/` without moving it. |
| `import <file>` | Check a file in `Import/` and move it into `Disk/` if the check passes. |
| `discard <file>` | Delete a file from `Import/`. |
| `exit` | Turn off the simulated computer and end the program. |

## How the code works

| Class | Responsibility |
| --- | --- |
| [`Main`](Main_environment/Main.java) | Loads the configuration, creates the `Computer` object, and starts the command loop. `handle()` splits each input line into a command and a file name, if present. |
| [`Computer`](Main_environment/Computer.java) | Stores the power state, checks file types and capacity, and works with the real files on disk. |
| `Computer.Settings` | Stores the computer name, operating system name, capacity, and lists of readable and writable extensions. `load()` starts with default settings and reads `key=value` lines from the configuration file. |
| `Computer.FileData` | Describes one file: its name, extension, size, time added to `Disk/`, and recorded modification time. |

[`config.txt`](Main_environment/config.txt) sets the capacity to `25600` KB, which the program displays as `25.00 MB`. The supplied configuration allows `create` and `write` for `txt` files only. It allows other types, such as `md` and `mp3`, for `import` and `read`. The `TEXT_TYPES` array determines which readable types print in the terminal: `txt`, `md`, `csv`, and `json`.

`Disk/` stores file contents between runs. [`filetimes.txt`](Main_environment/filetimes.txt) stores timestamp records in the format `fileName|addedTime|modifiedTime`. If two or more records have the same file name, the program uses the last record. Deleting a file does not remove its old records.

## Current limits

- The capacity is a simulator rule. The program checks capacity during `create` and `import`, but it does not check capacity when an external editor saves a file. Files placed directly in `Disk/` also bypass the check.
- `write` and opening media files require desktop support and a system application that can open the file.
- The program does not check the result of a file move or deletion. If the operating system rejects either action, the terminal can still report success.
