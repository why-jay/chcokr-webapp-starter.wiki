I do the following every time I bump the version of this repository.

First of all, I `vagrant up` a `ubuntu/trusty64` box.

Then I use the following script to prepare the Vagrant box.

```Bash
curl -sL https://deb.nodesource.com/setup_0.12 | sudo bash -
sudo add-apt-repository ppa:git-core/ppa -y
sudo apt-get update
sudo apt-get install g++ git nodejs -y
sudo apt-get clean
sudo npm install -g npm
cd /app
sudo npm install
sudo dd if=/dev/zero of=/EMPTY bs=1M
sudo rm -f /EMPTY
```

Then I make sure `npm start` and `npm run build` work. Sometimes these don't work immediately for weird reasons, but I eventually make them work.

Then I do `cat /dev/null > ~/.bash_history && history -c` to clear out the Bash history.

Then I capture the box using `vagrant package` and publish on Atlas.