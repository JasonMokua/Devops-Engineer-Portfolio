# Project: Provisioning and security

### Project Overview

I will be building and securing a Ubuntu server. The first step is to install and configure OpenSSH server to allow secure remote access.
Next, I will be creating individual accounts rather than allowing anyone to log in as root. 
Once the accounts have been created, I will modify the ssh daemon configuration file to strengthen the security.
This involves disabling logging in with passwords, blocking the root account from logging in and enabling SSH key authentication.

### Technologies Used
 - Ubuntu Server
 - OpenSSH
 - SSH Daemon
 - Windows 11
 - CMD (command prompt)
 - Public and Private keys


### Implementation Steps

First install and enable OpenSSH server. Next, check if it is enabled by looking at its status.
```
sudo apt install openssh-server
sudo systemctl enable ssh
sudo systemctl status ssh

```
Secondly, you generate a public and private key using ed25519 because its considered superior to other digital signature algorithms.
```
ssh-keygen -t ed25519

```
