#  SSH and tmux
This process is largely the same for both Ubuntu and MacOS X.  Differences will be explicitly marked.

First, some nomenclature:
* **Server**: Refers to the computer that you are connecting to. This computer will be the one hosting your notebooks and/or executing your code.
* **Client**: Refers to the computer that you are connecting from. In my case, it's my Macbook.
* **SSH**: Refers to a [secure shell](https://en.wikipedia.org/wiki/Secure_Shell), a secure method to establish an encrypted connection between two computers. When used as a verb, this will usually mean to establish a connection via the `ssh` terminal command.
* **Port Tunneling**: Here, I am only talking about local forwarding. Basically, this routes traffic from a server port to a client port. We will need this to access a remote notebook.
* **Port Forwarding**: This is sometimes used interchangeably with the previous term, but here, this refers to the port forwarding service offered on most routers. Your home router is assigned a single ip address that your home network shares to access the wider internet. A port forward rule on your router will forward traffic from outside on a certain port, to the computer's port you designate inside the network.
* **RSA Key-Pair**: A seemingly long set of random characters that represent a private-public key pair. When generated, this will create two files: `key` and `key.pub`. The public key will need to be added to your `.ssh/authorized_keys` file on your server. The private key will go on your client.
* **authorized_keys**: This is a file that usually lives in the home/.ssh directory of your server. It is simply a text file containing the contents of public keys, separated by a new line.

This guide assumes a few things:

1. You built a kick-ass machine-learnin' desktop whose power you want to exploit on the road (the server)
2. This box is running Ubuntu 16.04+
3. You have access to your router to modify settings for an easy connection

If you're using AWS, you're already connecting via SSH, so this guide does not apply to you.  For those of you who built your own machine, let's dive in:

## Initial Setup
* **SERVER**: We need to install openssh-server: `sudo apt-get install openssh-server`
* **CLIENT**: 
  * On Ubuntu: We need to install openssh-client: `sudo apt-get install openssh-client`
  * On Mac: An ssh client is installed by default
* We need the public IP address of your home network. On your server, type `what's my ip` in google or use this bash command, [source](https://unix.stackexchange.com/questions/22615/how-can-i-get-my-external-ip-address-in-a-shell-script): `dig +short myip.opendns.com @resolver1.opendns.com`
* This IP address actually points to your router.  That means SSH requests will need to be sorted by your router to a particular computer on your home network.  Practically, we'll want to use a specific port that has rules set up to point to your desktop.  To make this easier, you should:
  * You can change your router settings from its admin pages. You can usually access this on: 192.168.1.1, but check your router's documentation.
  * Assign your server a static ip address on your home network (these tend to look like 192.168.1.XXX)
  * We'll be using a specific port to connect to your desktop: the default is 22, I recommend using something random, max is 65535.
  * Your router has this port open and is using port-forwarding to channel requests on this port to your server.  You can test SSH connections while on your local home network by using the public IP address and port. Each router is different and this may take some digging into the docs to get right. When you log-in with the public ip, you'll use the port matching this forwarding rule. 

Initially, we will be able to SSH to the server using the same username and password that you use to login.  However, this is a very insecure method to connect so you will want to use a RSA Key-Pair instead. [This guide will take you through the steps of generating a new key.](https://help.ubuntu.com/community/SSH/OpenSSH/Keys)

## Setting Up the Server

Okay, so your server is up and it's running openssh-server. It has a static ip address on your home network. The router is forwarding traffic on a publicly exposed port to a port on your home server. And lastly, you have an RSA Key-Pair ready to go.

1. Your first connection to the server will use the insecure username/password method:
`ssh username@ip_address`

2. Next, generate an RSA key either on your client or server. Either way, you have to transfer part of the pair:
  * From the client, you can [secure copy](https://linuxize.com/post/how-to-use-scp-command-to-securely-transfer-files/) the public key to the server:

`scp -P PORT LOCAL_FILE user@PUB.LIC.IP.ADD:/remote/directory`

For example:

`scp -P 2222 ~/.ssh/rsa_key.pub admin@123.456.78.90:/home/admin/.ssh/`
  * Or, you can use email or a stick drive. Make sure to keep careful custody of these keys.

3. We need to [configure the sshd-server service](https://help.ubuntu.com/lts/serverguide/openssh-server.html) to disable password log-in and enable key connections. We do this, via nano or your favorite text editor:
* `sudo nano /etc/ssh/sshd_config`
- Add or change: `PubkeyAuthentication yes` 
- Add or change: `PasswordAuthentication no`
- Uncomment or add: `AuthorizedKeyFile    .ssh/authorized_keys`
- Change the port to one of your choosing if you like

4. Lastly, we need to authorize your public key by adding it to `~/.ssh/authorized_keys`. We can do that by cat'ing the public portion of your key pair to `authorized_keys`:
* `cd ~/.ssh`
* If `authorized_keys` does not exist: `touch authorized_keys`
* Copy the contents of your public key: `cat ~/LOCATION_OF_YOUR_KEY.PUB >> authorized_keys`
* Get permissions sorted out: `chmod ~/.ssh 700` and `chmod ~/.ssh/authorized_keys 600`

## Connecting to your Server

From the client, we have two options to connect to the server:
1. Point the `ssh` command to the private key in the `.ssh/` directory:
`ssh -i ~/.ssh/private_key username@PUB.LIC.IP.ADD -p PORT_YOU_ASSIGNED`
2. Add the private key to the Key Agent (`ssh` automatically looks here for keys when making a connection):
`ssh-add -K ~/.ssh/private_key`

### Mac OS X Differs Here:

On a Mac, you will need to run the above command each time after load up, or create a config file:
  * `nano ~/.ssh/config`
  * Next, add this text to the config file:
  ```
  Host *
   AddKeysToAgent yes
   UseKeychain yes
   IdentityFile ~/.ssh/YOUR_KEY_NAME
  ```

Then run: `ssh-add -K ~/.ssh/imarobitmac`

From that point on, you can just run: `ssh USER@PUB.LIC.IP.ADD -p PORT`

### For Jupyter Notebooks, we'll need to tunnel the notebook launched locally on your server into your client.

Run: `ssh ssh username@PUB.LIC.IP.ADD -p POR -L 8888:127.0.0.1:8888`

*Additionally, you can tunnel different ports and start notebook servers on different ports (you may be juggling multiple servers):
`jupyter notebook --port 88889`

## Installing Tmux

Tmux (and its alternatives) allow ssh sessions to persist past connection drops/broken pipes.  You may notice that eventually, your SSH connection will drop during inactivity.  This often causes on-going process on your server to cease executing.  With Tmux, your server will create and persist sessions independent of your connected state.  This is very useful when we're running programs/models that take some time to execute.

There are many guides on getting the most out of Tmux, but let's cover basics:

### Install it, Server and Client

On Ubuntu: `sudo apt-get install tmux`

On Mac: `brew install tmux`

### MacOS X: Integration with iTerm2

If you followed this guide from the beginning, you'll remember that we installed iTerm2 in the initial set up.  iTerm2 syncs nicely with Tmux (and you can check/change integration under iterm2 preferences).

### Creating a Tmux Session

* In iterm2, Connect via `ssh`
* On Server, start a session with: `tmux -CC` 
  * Alternatively, you can name sessions with: `tmux -CC new-session -s some_name`
* In the same terminal window, 'attach' to the session: `tmux a`
  * If you named the session, attach with: `tmux a -t some_name`

You'll often be in jupyter notebooks or other things which may occupy your terminal window.  Thankfully, you can create new windows (`cmd + n`) or tabs (`cmd + t`).  This will allow you to run a notebook and still have a live terminal for both your client and server.