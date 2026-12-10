# SSH Configuration

#### SSH Client
The SSH client checks its client configurations before attempting to connect with the server.
It checks the host headers and fills your command with the default settings if unspecified.
the client configuration for Windows is ```%USERPROFILE%\.ssh\config```   and for Linux it's ```/etc/ssh/ssh_config```

#### SSH Authentication 
If you are using SSH-key based authentication to log in, then SSH will use your private key file
to make a digital signature and then send it to Linux to verify it using authorised_key file.




