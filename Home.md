#How to prep Pi for CF card usage:

**Install Ubuntu Mate 16.04**
* Go to https://ubuntu-mate.org/raspberry-pi/ and download the image file
* Unzip file and write the .img file to an SD card. NOTE: This takes ~8GB of data, so use a >8GB SD card.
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
* `git clone git@github.com:bekr1039/gitpractice.git /home/<USER_NAME>/Desktop/cf_manager `
* `cd /home/<USER_NAME>/Desktop/cf_manager`
* `git config --global push.default matching`
* `git config --global user.name '[USER_NAME]'`
* `git config --global user.email '[USER_EMAIL]'`
* `git pull`

# Change crontab settings for automatic git pulling
* Type `crontab -e` in the command terminal and select nano as the default editor
* At the bottom of the file, create a new line and enter the following command:
`0 * * * * /home/<USER_NAME>/Desktop/cf_manager/gitPullManager `
* Once finished, type `CTRL-X` -> `Y` -> hit `<ENTER>`

# Edit gitPullManager for use
* Open gitPullManager with `sudo vi /home/<USER_NAME>/Desktop/cf_manager/gitPullManager`
* Change the two filepaths "file_path" and "command_file" by replacing 'ben' with username
* Save with `<ESC> :wq <ENTER>` 

