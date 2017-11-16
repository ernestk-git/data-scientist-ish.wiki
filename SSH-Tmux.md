#  SSH and tmux

This guide assumes a few things:

1. You built a kick-ass machine-learnin' desktop whose power you want to exploit on the road
2. This box is running Ubuntu 16.04
3. You have access to your router to modify settings for an easy connection
4. We'll refer to this desktop computer as your server

If you're using AWS, you're already connecting via SSH, so this guide does not apply to you.  For those of you who built your own machine, let's dive in:

* On Desktop: We need to install openssh-server: `sudo apt-get install openssh-server`
* We're going to want to use the public IP address of your desktop.  You can type `what's my ip` in google or use this bash command, [source](https://unix.stackexchange.com/questions/22615/how-can-i-get-my-external-ip-address-in-a-shell-script): `dig +short myip.opendns.com @resolver1.opendns.com`
* Note, this IP address actually points to your router.  That means SSH requests will need to be sorted by your router to a particular computer on your home network.  Practically, we'll want to use a specific port that has rules set up to point to your desktop.  This means we'll assume that:
    * Your desktop has a static ip address on your home network (these tend to look like 192.168.1.XXX)
    * We'll be using a specific port to connect to your desktop (the default is 22, I recommend using something crazy, max is 65535)
    * Your router has this port open (or is using port-forwarding to channel requests on this port to your desktop).  You can test SSH connections while on your local home network.  If you are unable to connect to your server, you may need to enable privileges on your router (admin page is typically 192.168.1.1, but you may need to look up for your particular router) with port forwarding (which forwards a request on a port to a specific IP address and port) or port triggering (which opens all requests on a specific port).  Because port 22 is a known commonly used port for creating admin-level connections, I highly recommend using another random port.
* By default, openssh-server allows login with your admin username and password.  That's fine for now, but we will want to disable password logins and use RSA keys instead, let's go ahead and log-in: `ssh DESKTOP_IP_ADDRESS`