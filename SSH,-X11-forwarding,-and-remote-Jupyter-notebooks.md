# Intro
These are notes on how to set up SSH meant as a reference for someone who's done it before; they aren't meant as a guide.

# Setting up SSH on a new host
```bash
# on the remote server (you usually only need to do this once per computer)
sudo apt install openssh-server # this installs and starts the ssh daemon

# these steps are optional
sudo nano /etc/ssh/sshd_config # (use any editor you like, nano is easy)
# PasswordAuthentication No
# X11Forwarding Yes

sudo systemctl restart sshd.service # this ensures the changes you made are loaded
hostname -I # gets the IP for your client to connect to
```
## Keys
### Mac
```bash
# on client (you need to do this each time you connect to a server with a new client)
# (pro tip: `C-x C-e` and `fc` can help edit multiline commands)
CLIENT="jonathanslaptop"
REMOTE="brontes"
EMAIL="jngould@umich.edu"
USER="jgould"
HOST="10.65.20.147"

FILE="${HOME}/.ssh/${CLIENT}_to_${REMOTE}"
ssh-keygen -t ed25519 -f $FILE -C $EMAIL
cat $FILE.pub | ssh $USER@$HOST "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
ssh $USER@$HOST -i $FILE
```
### Windows
```bash
# on client (you need to do this each time you connect to a server with a new client)
# (pro tip: `C-x C-e` and `fc` can help edit multiline commands)
# Do the following in windows powershell
$CLIENT="rioslaptop"
$REMOTE="rhea"
$EMAIL="riopar@umich.edu"
$USER="riopar"
$HOSTIP="10.65.20.147"
$FILE="$HOME\.ssh\${CLIENT}_to_${REMOTE}"
$CONTENTS = "Host $REMOTE
   hostname $HOSTIP # hostname -I
   user $USER
   IdentityFile $FILE"


$CONTENTS | Add-Content -Path $HOME\.ssh\config -Encoding utf8
## If config file does not already exist: 
## $CONTENTS | Out-File -FilePath $HOME\.ssh\config -Encoding utf8

ssh-keygen -t ed25519 -f $FILE -C $EMAIL
# when it asks for a passphrase, just hit 'enter'

$PUBKEY = Get-Content -Path "$FILE.pub" | Out-String
ssh $REMOTE "mkdir -p ~/.ssh; echo '$PUBKEY' >> ~/.ssh/authorized_keys"

# To connect to the remote:
ssh $REMOTE

```
## Configuring SSH
You will mainly use two files to configure SSH.
To configure system-wide settings (like enabling X11 or enabling password-only logins), edit `/etc/ssh/sshd_config` as root (after which you will often have to run `sudo systemctl restart sshd.service` to apply the changes.)
To configure user settings (like the default address, key file, or port for a certain server), you'll probably use `~/.ssh/config`.

Here's an example to what your `config` file might look like:

```
# this sections lets me authenticate with github automatically
Host *github.com
  IdentityFile /Users/jonathangould/.ssh/personal_github_keypair

# this section lets you type `ssh brontes` instead of `ssh jgould@10.65.20.147:22 -i ~/.ssh/jonathanslaptop_to_brontes`
Host brontes
  hostname 10.65.20.147 # update this with the result of running `hostname -I` on the remote server
  user jgould
  IdentityFile ~/.ssh/jonathanslaptop_to_brontes
  port 22 # 22 is the default port, making this line redundant
```
# Applications on top of SSH
## X11 forwarding (remote GUI)
To use X11 forwarding, 
```bash
(tycho) $ ssh brontes -X
(brontes) $ # now we're on the remote server
(brontes) $ xclock # this should make a clock appear on the client machine, tycho
```
## Jupyter Notebooks
Assume we're on tycho (the client) and want to connect to brontes (the server).
Secure way:
```bash
# on the (tycho)
(tycho) $ ssh brontes -L 1234:localhost:1234
(brontes) $ jupyter lab --no-browser --port 1234
# follow one of the links under the "Or copy and paste one of these URLs:" output in the jupyter server
```
Unsecure way:
```bash
(brontes) $ jupyter lab --no-browser --port 1234 --ip=0.0.0.0 # you could run this over ssh or just walk over
# on tycho go to the url "http://${BRONTES_IP}:1234/lab?token=${TOKEN}"
```