# SSH Configuration

#### SSH Client
The SSH client reads multiple client-side configuration files before attempting to connect with the server.
It checks the host headers and fills your command with the default settings if unspecified.
the client configuration for Windows is ```%USERPROFILE%\.ssh\config```   and for Linux it's ```/etc/ssh/ssh_config```

#### SSH Authentication 
If you are using SSH-key based authentication to log in, then SSH will use your private key file
to make a digital signature to prove to the server it has possession of the private key. The digital signature is sent, and Linux will use its public key in ```.ssh/authorized_keys``` 
that matches your private key to verify the signature. However, if you are not using 
key based authentication, then this part is skipped.

#### SSH Daemon
SSH Daemon (sshd) is the background process that receives the ssh connection. This configuration file, ```/etc/ssh/sshd_config ```, determines the port, 
which users are allowed or denied and what authentication methods are used.SSHD controls the server-side configuration.





