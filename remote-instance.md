# Git, Remote Instances, and Multiplexing with tmux

## Installing Git
In terminal, `sudo apt-get -y install git` or whichever package manager you're using: `sudo yum install git -y`

-y Automatically says `yes` to any prompt; convenient for automation.

## Installing tmux
`sudo apt-get install tmux`

SSH opens a connection to the terminal of a remote instance by creating a new live session.  Unfortunately, when the session ends, any ongoing process will be closed with the session.  In order to get around this limitation, you can run your session within a multiplexer, which creates on-going sessions that persist independently of your SSH connection.

Tmux, in addition to other alternatives like screen, allows a user to create a persistent session and continuously connect and disconnect from it.  In this way, processes can be allowed to continuously operate (for a web server, or repeating process).  Furthermore, tmux offers advanced windowing options allowing a user to manage a concurrent session with multiple windows and tabs.

### Creating a Session in Tmux [Cheatsheet](https://tmuxcheatsheet.com/)
`tmux -CC` will create an unnamed default session.
`tmux -CC a` will attach to the default unnamed session.
`ctrl+d` will detach and deactivate an ongoing tmux session.

## Crontab

Crontab is a useful utility that allows a user to repeatedly run a command repeated up to a minute-to-minute granularity as a background service.

`crontab -e` edits the crontable list of commands to run
`crontab -l` lists the crontable table of commands

Commands are written like: `* * * * * COMMAND_HERE`

The first *: Minutes [0-59]
The second *: Hour [0-23] 0 being midnight
The third *: Day [1-31]
The fourth *: Month [1-12]
The fifth *: Day of Week [0-7] 0/7 both Sunday

For example, let's say you have a python script that pulls data from a site and writes it to a file.  You might want to repeat this every hour, so we write: `* 1 * * * python my_scrape_script.py` in `crontab -e`.  The process will execute after you exit editing the crontab table.