# Linux Shell in C

I built a custom command-line shell in C for CMSC 421 (Operating Systems) at UMBC to understand what happens between typing a command and seeing its result. The project explores how a user-space program interprets input, starts other processes, and interacts with Linux.

**Environment:** C · Linux · Debian · QEMU · Git

## 1. What I built

SimpleShell provides its own interactive prompt, runs external Linux commands, and recognizes built-in commands for viewing command history, reading kernel information through the proc filesystem, and exiting. It also records commands in a session log and handles unsuccessful commands without stopping the shell.

## 2. Architecture and design

The terminal is the interface where I type commands; the shell is the program interpreting those commands. For an external foreground command, the shell separates the input into arguments, creates a child process, and lets the child execute the requested program. The parent waits for the child to finish before accepting another command.

```mermaid
flowchart TD
    A["Terminal input"] --> B["SimpleShell: parse and classify command"]
    B --> C{"Built-in or external?"}
    C -->|"Built-in"| D["Handle shell-specific functionality"]
    C -->|"External"| E["Create child process"]
    E --> F["Child executes requested program"]
    E --> G["Parent waits for child"]
    F --> G
    G --> H["Return to prompt"]
    D --> H
```

*Conceptual flow for a command that returns control to the shell; a valid exit command terminates the session instead.*

The design connects several operating systems concepts:

- **Process lifecycle:** The fork, exec and wait model allows the shell to run commands without replacing itself.
- **Command parsing:** Input must be interpreted as a sequence of arguments, with quoted text preserved as a single argument.
- **Session history:** Commands are logged to a regular file, while the history built-in presents recent commands from the current session. Starting a new session begins a fresh history.
- **Kernel information:** The shell provides a way to read information exposed through the virtual proc filesystem.

## 3. My biggest challenges: parsing input and managing processes

Two parts of this project that stood out to me were interpreting the user's input and understanding how my shell could run another program without terminating itself.

At first glance, splitting a command into arguments seems as simple as separating words at spaces. But a quoted phrase such as "Hello Linux World" needs to remain one argument, not three. Revisiting the project, I used a formatted-output command that places each string argument inside brackets. Unlike a simple echo command, this made it possible to see whether the quoted phrase had been preserved correctly. The result was a single bracketed phrase, confirming the behavior I expected.

The other challenge was understanding the relationship between the parent shell and its child processes. Executing another program directly inside the parent would replace the shell, so creating a child first is necessary to preserve the interactive session. I also tested a foreground command that pauses for five seconds and observed that my prompt returned only after the command completed. An unknown command produced an error while leaving the shell available for further input.

These tests helped me connect the functions I had learned in class to behavior I could observe in the terminal. I gained a better understanding of why a shell must handle input carefully and manage the lifetime of the processes it launches.

## 4. Demonstration and validation

Terminal testing in my Debian VM confirmed external command execution, quoted argument handling, foreground process waiting, reading kernel information, session history logging, invalid command handling, and controlled termination.

**[Watch the 45-second terminal demonstration](./linux-shell-demo.mp4)**

| Time | Behavior verified |
| --- | --- |
| 0:00–0:13 | Launch SimpleShell, execute an external command, and preserve a quoted argument. |
| 0:13–0:23 | Wait for a foreground child and read system uptime from the proc filesystem. |
| 0:23–0:32 | Handle an unknown command and reject an invalid exit argument. |
| 0:32–0:45 | Display recent commands, exit, and inspect the saved command log. |

The formatted-output test shows that quoted text is passed as one argument. Both error tests leave the shell running, and the final file read demonstrates that commands were logged to disk.

## 5. What I would do differently

If I were to rebuild this project, I would spend more time understanding what happens between entering a command and seeing the result. Revisiting my shell made me realize how many things Bash normally handles that I had taken for granted.

- **Security:** I would restrict the permissions on the command-history file so that other users cannot read potentially sensitive commands. This would let me apply the principle of least privilege to a feature I implemented myself.
- **Input handling:** I would add more shell expansion features, starting with tilde expansion. While revisiting my project, I tried using `~` in a path and saw an error because my shell passed it literally. That helped me understand how a shell can transform input before passing arguments to another program.
- **History across sessions:** I would add an option to restore previous command history when the shell starts. The original design focused on session-based history; I would also consider how to protect and manage retained history as part of that change.
- **Development process:** I would spend more time tracing the parent and child process lifecycle before implementing command execution. Understanding why the parent remains alive while the child runs another program makes the implementation much easier to reason about.

This project gave me a new appreciation for the command line I use every day. I want to carry that understanding into my cybersecurity studies, especially when investigating Linux processes, user activity, and access permissions.

## 6. Technical skills

- C programming
- Linux process creation and execution
- Foreground process management
- Command-line argument parsing
- Error handling and input validation
- Linux proc filesystem and regular-file logging
- Debian, QEMU, Git and GitHub

---

Complete source code is maintained in a private academic repository. Private review may be arranged upon request, subject to course policy.
