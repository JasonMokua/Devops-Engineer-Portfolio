```mermaid
flowchart TD
    A["Windows 11 Host - SSH Client"]
    B["VirtualBox Port Forwarding"]
  c["OpenSSH Server sshd "]
    d[" SSH Key Authentication "]
    E[" Dedicated user Jason "]
    f[" Secure Remote Access"]
    A -->|"localhost:22"| B -->|["Forward to guest:22"]| c --> d --> E --> f
 ```
