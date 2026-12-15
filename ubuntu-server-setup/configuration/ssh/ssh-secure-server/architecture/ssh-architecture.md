```mermaid
flowchart TD
    A["Windows 11 Host"]
    B["Ubuntu Server"]
  c["OpenSSH Server sshd "]
    d[" SSH Key Authentication "]
    E[" Dedicated user Jason "]
    f[" Secure Remote Access"]
    A -->|"SSH connection"| B --> c --> d --> E --> f
 ```
