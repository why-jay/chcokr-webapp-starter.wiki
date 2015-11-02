I do the following every time I bump the version of this repository.

First of all, I `vagrant up` a `ubuntu/trusty64` box inside this repository.

Then I use the following script to prepare the Vagrant box:

```Bash
curl -sL https://deb.nodesource.com/setup_0.12 | sudo bash -
sudo add-apt-repository ppa:git-core/ppa -y
sudo apt-get update
sudo apt-get install g++ git nodejs -y
sudo npm install -g npm
cd /app
sudo npm install
```

Then I make sure `npm start` and `npm run build` work. Sometimes these don't work immediately for weird reasons, but I eventually make them work.

Then I run the following script to clean out the box
([thanks](https://scotch.io/tutorials/how-to-create-a-vagrant-base-box-from-an-existing-one#make-the-box-as-small-as-possible)):

```Bash
sudo apt-get clean
sudo dd if=/dev/zero of=/EMPTY bs=1M
sudo rm -f /EMPTY
cat /dev/null > ~/.bash_history && history -c
```

Then I capture the box using `vagrant package` and publish on Atlas.