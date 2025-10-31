### ⚠️ Warning
These are notes on how to set up SSH meant as a reference for someone who's done it before; they aren't meant as a guide. If you can't at least answer the question "In which directory are a Linux user's private keys stored by default?" off the top of your head, this document won't have enough detail for you to learn how to use SSH effectively and safely; it was originally written with brevity in mind, not clarity. Fortunately, there are a lot of really good guides to using SSH online, and so I recommend either googling one ([this one](https://www.digitalocean.com/community/tutorials/how-to-use-ssh-to-connect-to-a-remote-server) seems fine) or asking someone else in the lab for guidance. [This](https://docs.google.com/presentation/d/1Q_CnY_qydlKG4d3de8I-0fy8rUQDAnVHKLbudx_SpIE/edit?usp=sharing) slideshow also explains some of these commands in more detail.

# Configuring a new client
todo: maybe use [ssh-import-id](https://github.com/dustinkirkland/ssh-import-id)?
## Creating a Key pair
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
# Do the following in windows powershell
$CLIENT="rioslaptop"
$REMOTE="rhea"
$EMAIL="riopar@umich.edu"
$USER="riopar"
$HOSTIP="10.65.20.147"
$FILE="$HOME\.ssh\${CLIENT}_to_${REMOTE}"
$CONFIG_ENTRY = "Host $REMOTE
   hostname $HOSTIP # hostname -I
   user $USER
   IdentityFile $FILE"


ssh-keygen -t ed25519 -f $FILE -C $EMAIL
# when it asks for a passphrase, just hit 'enter'

$PUBKEY = Get-Content -Path "$FILE.pub" | Out-String

$CONFIG_ENTRY | Add-Content -Path $HOME\.ssh\config -Encoding utf8NoBOM

## If config file does not already exist: 
## $CONTENTS | Out-File -FilePath $HOME\.ssh\config -Encoding utf8NoBOM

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
# this section lets me authenticate with github automatically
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

## Jupyter notebooks on multiple (local) computers
This is basically Jonathan's workflow YMMV
```bash
tmux
# make panes and log into the servers
# (in tmux prompt) :set synchronize-panes on

w # check who's logged in

cd [your directory]
git pull
conda activate [your repo]
PS1="($(hostname)) $ "
pytest
jupyter notebook password # please make sure you understand what the security implications of this workflow are
OUTFILE=$(mktemp)
ERRFILE=$(mktemp)
PORT=1234
echo "$OUTFILE" > ./workspace/al_generated/jupyter_outfile
echo "$ERRFILE" > ./workspace/al_generated/jupyter_errfile
jupyter lab . --no-browser --ip=0.0.0.0 --port=$PORT 1>$OUTFILE 2>$ERRFILE &
for address in $(hostname -I); do echo http://$address:$PORT; done
```

# Setting up SSH on a new host (more for admins)
```bash
# on the remote server (you usually only need to do this once per computer)
sudo apt install openssh-server # this installs and starts the ssh daemon
sudo service ssh start #/restart
sudo systemctl status ssh

# these steps are optional
sudo vi /etc/ssh/sshd_config # (use any editor you like, nano is easy)
# PasswordAuthentication No
# X11Forwarding Yes

sudo systemctl restart sshd.service # this ensures the changes you made are loaded
hostname -I # gets the IP for your client to connect to
```