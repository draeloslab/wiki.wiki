# Setting up SSH
TODO
## Keys
TODO
## Configuring SSH
You will mainly use two files to configure SSH.
To configure system-wide settings (like enabling X11 or enabling password-only logins), edit `/etc/ssh/sshd_config` as root (after which you will often have to run `sudo systemctl restart sshd.service` to apply the changes.)
To configure user settings (like the default address, key file, or port for a certain server), you'll probably use `~/.ssh/config`.
# Applications on top of SSH
TODO
## X11 forwarding (remote GUI)
TODO
## Jupyter Notebooks
TODO