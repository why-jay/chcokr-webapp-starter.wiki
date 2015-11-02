I use the following script to prepare the Vagrant box published on Atlas.

```Bash
curl -sL https://deb.nodesource.com/setup_0.12 | sudo bash -
sudo add-apt-repository ppa:git-core/ppa -y
sudo apt-get update
sudo apt-get install g++ git nodejs -y
sudo npm install -g npm
git --version
```