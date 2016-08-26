#How to prep Pi for CF card usage:

**Install Ubuntu Mate 16.04**
* Go to https://ubuntu-mate.org/raspberry-pi/ and download the image file
* Unzip file and write the .img file to an SD card. NOTE: This takes ~8GB of data, so using an 8GB SD card sometimes doesn't work.
* Insert SD card into Pi and boot it up
* Create username and password as desired
* Set time zone and other preferences accordingly.

**Once Pi is set up:**
# Prepare SSH connection
* Install git by typing into the command terminal: `sudo apt-get install git`
* Create SSh key with `ssh-keygen -t rsa` and leave all questions blank.
* Type `cat .ssh/id_rsa.pub` and copy the public key. 
* Upload this key to the git repo by signing in to the repo account and clicking on "account"

# Connect to Git Repo
* NOTE: The git clone filepath below will change once this program is accepted for official use.
* `git clone ssh://cfcreate@staging.watermillsupport.com/home/cfcreate/CF_Creation/ /home/*/Desktop/cf_manager/cf_repo `
* `cd /home/<USER_NAME>/Desktop/cf_manager/cf_repo`
* `git config --global push.default matching`
* `git config --global user.name '[USER_NAME]'`
* `git config --global user.email '[USER_EMAIL]'`
* `git pull`

# Change crontab settings for automatic git pulling
* Type `crontab -e` in the command terminal and select nano as the default editor
* At the bottom of the file, create a new line and enter the following command:
`0 * * * * /home/*/Desktop/cf_manager/gitPullManager `
* Once finished, type `CTRL-X` -> `Y` -> hit `<ENTER>`


