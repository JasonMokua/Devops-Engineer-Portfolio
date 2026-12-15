```mermaid
flowchart TD
    A["Windows 11 Host"]
    B["Ubuntu Server"]
  c["OpenSSH Server sshd "]
    d["Public Key Authorized_key"]
    A -->|"SSH connection"| B --> c -->d
 ```
