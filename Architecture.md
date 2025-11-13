# Architecture of Linux

The diagram shows layers:

```
          +-------------------+
          |   Applications    |
          +-------------------+
                   ▲
                   |
          +-------------------+
          |       Shell       |
          |  (e.g., Bash, Zsh)|
          +-------------------+
                   ▲
                   |
          +-------------------+
          |      Kernel       |
          | - Hardware control|
          | - CPU Scheduling  |
          | - Memory Mgmt     |
          +-------------------+
                   ▲
                   |
          +-------------------+
          |     Hardware      |
          | (CPU, RAM, Disk)  |
          +-------------------+
```

👉 Summary: User → Shell → Kernel → Hardware.
```
 



The diagram shows layers:  
- Hardware – Physical parts like CPU, RAM, Disk.  
- Kernel – The core of the OS.  
  - Directly talks to the hardware.  
  - Translates user commands into machine instructions.  
  - Handles CPU scheduling, memory, and device control.  
  - Acts as a bridge between hardware and shell.  
- Shell – Interface between the user and kernel.  
  - When you type a command in Linux (like ls), the shell sends it to the kernel.  
  - Examples: Bash shell, Zsh.  
- Applications – Software like browsers, editors, or custom programs.

👉 Summary: User → Shell → Kernel → Hardware.
