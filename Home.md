## Setup for nbp
### Requirements

* Python >= 3.6
* Some additional packages
* git

**Debian 9**
```bash
sudo apt-get install build-essential libssl-dev libffi-dev python3-pip sshpass git
```
**CentOS 7**
```bash
sudo yum install python3-pip sshpass
```
**MacOS**
```bash
sudo easy_install pip
```
For sshpass read [this](https://gist.github.com/arunoda/7790979)

### Installation
Setup virtualenvwrapper. You can look at official
[documentation](https://virtualenvwrapper.readthedocs.io/en/latest/install.html) or follow instructions below:
```bash
sudo pip install virtualenv virtualenvwrapper
echo 'export WORKON_HOME=$HOME/.virtualenvs' >> ~/.bashrc
echo 'source /usr/local/bin/virtualenvwrapper.sh' >> ~/.bashrc
```
For MacOS also run: `echo '[ -r ~/.bashrc ] && source ~/.bashrc' >> .bash_profile`

In sub-folder `install/` we have different requirements files. To install the 
latest, run the following commands:
```bash
https://github.com/fri-it2/nbp.git
cd nbp
mkvirtualenv nbp -p "$(which python3)" -a "$(pwd)" -r $(ls ./install/*.nbp | tail -1)
```
To activate or exit virtual environment : `workon nbp` & `deactivate`.
