Check that you don't have any uncommitted changes:
```
cd your/repo
git status
```
Copy your repo onto a USB:
```
cp -r path/to/your/repo /media/[your username]/[usb name]
# unmount the USB
```
(If you're ever using this copy to recover your repo, note `cp -r X/*` doesn't copy files that start with a ".", like the ".git" directory.)

Install the necessary libraries:
```
pip install nbstripout git-filter-repo
```

(Optinally) install `nbstripout` as a git filter:
```
nbstripout --install # this needs to be run in your repo
```

Download `lint-history`; this is a script that will apply a command to every non-blob in your repo history.
It's from the official git-filter-repo repository; I skimmed it, it seems reasonable.
```
wget https://raw.githubusercontent.com/newren/git-filter-repo/refs/heads/main/contrib/filter-repo-demos/lint-history
```
Rewrite the repo history:
```
python lint-history nbstripout
```
push all the changes to github:
```
# git-filter-repo removed the remote information
git remote add "origin" git@github.com:User/UserRepo.git # use the ssh URL for your repo

# for x in [your_branches]:
git branch --set-upstream-to=origin/x x

# be careful with this step, this is where you can lose the backup files in your repo
git push --all origin -u --force
```
cleanup lint-history
```
trash lint-history # I recommend using trash instead of rm, but you can use rm instead
```