Welcome to the zigbee2mqtt wiki!
[Original](https://github.com/Koenkk/zigbee2mqtt/wiki)


`sudo curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash `

`sudo apt-get install -y nodejs git make g++ gcc`

`sudo git clone https://github.com/tomsktpi/zigbee2mqtt.git /opt/zigbee2mqtt`

`sudo chown -R orangepi:orangepi /opt/zigbee2mqtt`


`cd /opt/zigbee2mqtt`

`sudo apt-get install python-dev`

`npm install`



***

[Install Armbian](https://www.home-assistant.io/blog/2017/05/13/home-assistant-on-orange-pi-zero/)

Armbian image for Orange Pi PC [here](https://www.armbian.com/orange-pi-pc/)



//sudo apt-get upgrade --???

`sudo apt-get update`

`sudo apt-get install python3-dev python3-setuptools python3-wheel python3-pip python3-venv libffi-dev`


`pyvenv-3.5 homeassistant`

`cd homeassistant && source bin/activate`

`~/homeassistant$ pip3 install --upgrade pip`

`~/homeassistant$ pip3 install homeassistant`

`hass --open-ui`

For Ubuntu 14

sudo apt-get install build-essential libssl-dev libffi-dev python3.6-dev

python3.6 -m venv --without-pip homeassistant

source homeassistant/bin/activate

curl https://bootstrap.pypa.io/get-pip.py | python

deactivate

source homeassistant/bin/activate

pip3 install homeassistant




***


Configuring a remote for a [fork](https://help.github.com/articles/configuring-a-remote-for-a-fork/)

 `git remote -v`

 `git remote rename origin upstream` if nessessary

`git remote set-url origin https://github.com/tomsktpi/zigbee2mqtt.git`

`git remote add upstream https://github.com/Koenkk/zigbee2mqtt.git`  if original this


> example:
> git remote -v

> origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)

> origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)

> upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (fetch)

> upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (push)


[syncing-a-fork](https://help.github.com/articles/syncing-a-fork/)

`git fetch upstream`

`git checkout master`

`git merge upstream/master`

`git push`




