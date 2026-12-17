```mermaid
flowchart TD
    A[" Windows 11 Host - SSH Client"]
    B[" VirtualBox NAT Port Forwarding"]
  c[" Ubuntu server - Guest IP: 10.0.2.15 "]
    d[" OpenSSH server TCP Port 22 "]
    E[" UFW firewall"]
    f["SSH Authentication"]
    A -->|"localhost:22"| B -->|"Forward to guest:22"| c --> d --> E --> f
 ```
