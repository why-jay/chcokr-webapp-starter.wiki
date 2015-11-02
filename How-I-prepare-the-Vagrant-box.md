I do the following every time there is a change to the dependencies in `package.json`.

First of all, I `vagrant up` a `ubuntu/trusty64` box.

Then I use the following script to prepare the Vagrant box.

```Bash
curl -sL https://deb.nodesource.com/setup_0.12 | sudo bash -
sudo add-apt-repository ppa:git-core/ppa -y
sudo apt-get update
sudo apt-get install g++ git nodejs -y
sudo npm install -g npm
cd /app
sudo npm install
```

Then I make sure `npm start` and `npm run build` work, and publish on Atlas.