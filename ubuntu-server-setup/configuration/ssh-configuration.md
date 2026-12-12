# SSH Configuration

#### The purpose of each SSH configuration file and the different between SSH server and SSH client
The purpose of  ```/etc/ssh/sshd_config``` is to define the rules and settings for incoming clients connecting to the server.
The purpose of ```/etc/ssh/ssh_config```  is for the client machine to define the default connection parameters.
The purpose of ```/etc/ssh/ssh_hosts_*``` is to prove the host’s server identity and there are multiple keys because some clients use different encryption algorithms.
The purpose of ```~/.ssh/authorised_keys``` is to hold the public key of  trusted clients and SSH uses these keys to prove that an incoming client connection has the corresponding private key.
 ```~/.ssh/known_hosts``` is used to store the host keys (public keys) that you have previously trusted and connected to. 
 A client SSH is the computer that's trying to connect to the SSH server and the SSH server is the computer that is being connected to.

#### Generate and configure SSH keys
 An SSH key-pair is two files that are generated ( a public and private file). They are asymmetric encryption using two different keys. One key encrypts and the other key decrypts. Public keys are safe to share with others while privates should only be stored on your computer and never be shared. Key-based authentication is beneficial because you don’t have to continually log in and enter your password. Additionally, it is more secure than having a password that can be cracked. Authorised keys are used to store trusted clients' public keys.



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





