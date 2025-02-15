Of course, I'm trying to never have breaking changes here, but as of today, 2/14/2025, NixBook installed before today won't auto update their own config.

You can see if this affects you by running

```
sudo systemctl status auto-update-config
```

In short, I had to do a refresh of the git repo to clear out older history that was accidentally checked in when the project was new, making the repo MUCH bigger than it had to be.  It has been cleaned up now, but when the system tries to auto update it's own config because of a git conflict in history.

The solution is simple though, simply go to /etc/nixbook and run

```
sudo git pull --rebase
```