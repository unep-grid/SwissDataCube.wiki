`wget https://storage.googleapis.com/pub/gsutil.tar.gz`

`tar xfz gsutil.tar.gz -C $HOME`

`rm gsutil.tar.gz`

`sudo nano /etc/bash.bashrc`

`# Add at the end "export PATH=${PATH}:$HOME/gsutil"`

`source /etc/bash.bashrc`

`sudo apt-get install gcc python-dev python-setuptools`

`sudo easy_install -U pip`

`sudo pip uninstall crcmod`

`sudo pip install -U crcmod`

`# Test installation`

`source /home/sdcuser/Datacube/datacube_env/bin/activate`

`python2 ~/gsutil/gsutil.py version -l # Do not accept to update`

`# If you get “compiled crcmod: True” you are fine`

`Then get the .boto file`

`python2 ~/gsutil/gsutil.py config`

`# Follow the instructions (you need to have a Google account)`

`deactivate`