# Git, Remote Instances, and Multiplexing with tmux

## Installing Git
In terminal, `sudo apt-get -y install git` or whichever package manager you're using: `sudo yum install git -y`

-y Automatically says `yes` to any prompt; convenient for automation.

## Installing tmux
`sudo apt-get install tmux`

SSH opens a connection to the terminal of a remote instance by creating a new live session.  Unfortunately, when the session ends, any ongoing process will be closed with the session.  In order to get around this limitation, you can run your session within a multiplexer, which creates on-going sessions that persist independent of your SSH connection.

Tmux, in addition to other alternatives like screen, allows a user to create a persistent session and continuously connect and disconnect from it.  In this way, processes can be allowed to continuously operate (for a webserver, or repeating process).  Furthermore, tmux offers advanced windowing options allowing a user to manage concurrent session with multiple windows and tabs.

### Creating a Session in Tmux (Cheatsheet)[https://tmuxcheatsheet.com/]
`tmux -CC` will create an unnamed default session.
`tmux -CC a` will attach to the default unnamed session.
`ctrl+d` will detach and deactivate an ongoing tmux session.
