#  SSH and tmux
This process is largely the same for both Ubuntu and MacOS X.  Differences will be explicitly marked.

This guide assumes a few things:

1. You built a kick-ass machine-learnin' desktop whose power you want to exploit on the road
2. This box is running Ubuntu 16.04
3. You have access to your router to modify settings for an easy connection
4. We'll refer to this desktop computer as your server
5. The computer you use to connect to your desktop/server will be called the client.

I use my home desktop as my server and my macbook as my client, for instance.

If you're using AWS, you're already connecting via SSH, so this guide does not apply to you.  For those of you who built your own machine, let's dive in:

* On Desktop: We need to install openssh-server: `sudo apt-get install openssh-server`
* On a client Ubuntu installation (like your laptop): We need to install openssh-client: `sudo apt-get install openssh-client`
* We're going to want to use the public IP address of your desktop.  You can type `what's my ip` in google or use this bash command, [source](https://unix.stackexchange.com/questions/22615/how-can-i-get-my-external-ip-address-in-a-shell-script): `dig +short myip.opendns.com @resolver1.opendns.com`
* Note, this IP address actually points to your router.  That means SSH requests will need to be sorted by your router to a particular computer on your home network.  Practically, we'll want to use a specific port that has rules set up to point to your desktop.  This means we'll assume that:
    * Your desktop has a static ip address on your home network (these tend to look like 192.168.1.XXX)
    * We'll be using a specific port to connect to your desktop (the default is 22, I recommend using something crazy, max is 65535)
    * Your router has this port open (or is using port-forwarding to channel requests on this port to your desktop).  You can test SSH connections while on your local home network.  If you are unable to connect to your server, you may need to enable privileges on your router (admin page is typically 192.168.1.1, but you may need to look up for your particular router) with port forwarding (which forwards a request on a port to a specific IP address and port).  Because port 22 is a known commonly used port for creating admin-level connections, I highly recommend using another random port.

Initially, we will be able to SSH to the Desktop using the same username and password that you use to login to the desktop.  However, this is a very insecure method to connect so you will want to use a RSA Key instead. [This guide will take you through the steps of generating a new key.](https://help.ubuntu.com/community/SSH/OpenSSH/Keys)

You can connect to your desktop with its ip address using the `ssh` command:
`ssh username@ip_address`

After you generate an RSA Key and get it copied over to your desktop, open sshd_config on your desktop in your favorite editor and make the following changes (make sure the lines are not commented out with a `#`):
* Change the default port (pick a big number)
* PubkeyAuthentication yes
* PasswordAuthentication no

Now, when you connect, you'll need to add your key to the Key Agent:
* `ssh-add -K ~/.ssh/imarobitmac`

### Mac OS X Differs Here:

On Mac, you will need to run the above command each time after load up, or create a config file:
  * `nano ~/.ssh/config`

Next, add this text to the config file:
```
Host *
 AddKeysToAgent yes
 UseKeychain yes
 IdentityFile ~/.ssh/YOUR_KEY_NAME
```

Then run: `ssh-add -K ~/.ssh/imarobitmac`

## Connecting to your Server

Run: `ssh server_user_name@public_ip -p port_you_assigned`

### For Jupyter Notebooks, we'll need to tunnel the notebook launched locally on your server into your client.

Run: `ssh server_user_name@public_ip -p port_you_assigned -L 8888:127.0.0.1:8888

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