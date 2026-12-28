Linux Architecture Notes

Day 02 – 90DaysOfDevOps

1. Linux Architecture

Linux has three important components:

- Kernel: The core part of Linux. It manages hardware, CPU, memory, processes, and devices.
- User Space: The environment where users run applications, commands, and programs.
- Init/systemd: The first process started during boot (usually PID 1). It initializes the system and manages services.

2. Process Management

- A process is a running instance of a program.
- Every process has a unique Process ID (PID).
- Linux creates processes using "fork()" or "clone()" and loads programs using "exec()".
- The kernel manages process execution and allocates CPU and memory resources.
- Example: Running "ping google.com" creates a process.

3. Process States

- Running (R): Process is running or ready to use CPU.
- Sleeping (S): Process is waiting for an event or input.
- Uninterruptible (D): Process is waiting for I/O operations.
- Stopped (T): Process is temporarily paused.
- Zombie (Z): Process has finished, but its parent has not collected its exit status.

4. What is systemd?

systemd is a system and service manager in Linux.

- Starts services during system boot.
- Manages background services.
- Starts, stops, and restarts services.
- Helps monitor service status.
- Works with system logs through journald.

Useful commands:

- "systemctl start nginx" – Start a service.
- "systemctl stop nginx" – Stop a service.
- "systemctl restart nginx" – Restart a service.
- "systemctl status nginx" – Check service status.
- "journalctl -u nginx" – View service logs.

5. Five Daily Linux Commands

Command| Purpose

- "ps aux"| View running processes

- "top"| Monitor CPU and memory usage

- "free -h"| Check memory usage

- "df -h"| Check disk space

- "ip addr"| View network interfaces and IP addresses

Conclusion:

Understanding Linux architecture, processes, and systemd helps DevOps engineers troubleshoot system issues, monitor resources, and manage services efficiently.
