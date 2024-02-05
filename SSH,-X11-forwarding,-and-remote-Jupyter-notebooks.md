# Setting up SSH
```bash
# on server
sudo apt install openssh-server
# sudo vim /etc/ssh/sshd_config # ensure "X11Forwarding Yes"
# sudo systemctl restart sshd.service
hostname -I # gets the IP to connect to
```
## Keys
```bash
# on client
CLIENT="jdglaptop"
REMOTE="brontes"
EMAIL="jngould@umich.edu"
USER="jgould"
HOST="10.65.20.147"

FILE="/Users/jonathangould/.ssh/${CLIENT}_to_${REMOTE}"
ssh-keygen -t ed25519 -f $FILE -C $EMAIL
cat $FILE.pub | ssh $USER@$HOST "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
ssh $USER@$HOST -i $FILE
```
## Configuring SSH
You will mainly use two files to configure SSH.
To configure system-wide settings (like enabling X11 or enabling password-only logins), edit `/etc/ssh/sshd_config` as root (after which you will often have to run `sudo systemctl restart sshd.service` to apply the changes.)
To configure user settings (like the default address, key file, or port for a certain server), you'll probably use `~/.ssh/config`.

```
Host *github.com
  IdentityFile /Users/jonathangould/.ssh/personal_github_keypair

Host brontes
  hostname 10.65.20.147
  user jgould
  IdentityFile ~/.ssh/jdglaptop_to_brontes
  port 22
```
# Applications on top of SSH
## X11 forwarding (remote GUI)
To use X11 forwarding, 
```bash
ssh brontes -X
$ # (on the remote server)
$ xclock
```
## Jupyter Notebooks
```bash
# on remote server
jupyter lab --notebook-dir="~" --ip 0.0.0.0 # --certfile mycert.pem --keyfile mykey.key
```