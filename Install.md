Welcome to the openstates wiki!

Install for Mac OS X:

```
brew update
brew install mysql
brew install python
mkdir ~/Virtualenvs
mate ~/.zshrc.local (or other profile) and add: 

	# python options
	# pip should only run if there is a virtualenv currently activated
	export PIP_REQUIRE_VIRTUALENV=true
	export WORKON_HOME=~/Virtualenvs	
	gpip(){
	   PIP_REQUIRE_VIRTUALENV="" pip "$@"
	}

source ~/.zshrc.local	
gpip install virualenvwrapper
source /usr/local/bin/virtualenvwrapper.sh
mkdir -p ~/Dev
cd ~/Dev
git clone git@github.com:AdvancedEnergyEconomy/openstates.git
cd openstates
mkvirtualenv openstates
workon openstates
pip install -r requirements.txt
```