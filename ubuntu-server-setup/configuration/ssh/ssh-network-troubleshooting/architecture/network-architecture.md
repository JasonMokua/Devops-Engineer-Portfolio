```mermaid
flowchart TD
    A["Windows 11 Host - SSH Client"]
    B["VirtualBox Port Forwarding"]
  c["OpenSSH Server sshd "]
    d[" SSH Key Authentication "]
    E[" Dedicated user Jason "]
    f[" Secure Remote Access"]
    A -->|"SSH connection"| B --> c --> d --> E --> f
 ```
