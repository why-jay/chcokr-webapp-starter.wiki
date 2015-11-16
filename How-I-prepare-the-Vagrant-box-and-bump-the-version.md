I do the following every time I bump the version of this repository.

First of all, I `vagrant up` the following `Vagrantfile` inside this repository:

```Ruby
Vagrant.configure(2) do |config|
  config.vm.box = "ubuntu/trusty64" # This is the base box.
  config.vm.synced_folder ".", "/app"
  config.vm.provider "virtualbox" do |vb|
    vb.memory = "2048" # npm install seems to require a bit of RAM.
  end

  # Without this, the simple `vagrant ssh` using default private key won't work.
  # See https://github.com/mitchellh/vagrant/issues/5186
  config.ssh.insert_key = false
end
```

Then, inside the box (`vagrant ssh`), I use the following script to prepare it:

```Bash
curl -sL https://deb.nodesource.com/setup_0.12 | sudo bash - # Node 4.x doesn't seem to work yet.
sudo apt-get update
sudo apt-get install -y g++ nodejs # g++ is needed for one of the package.json dependencies
sudo npm install -g npm # Install the latest version of npm.
rm -rf /app/node_modules # Disregard any existing local dependencies.
cd /app && sudo npm install # Install all the local dependencies.
```

Then I make sure `npm start` and `npm run build` work inside `/app`. Sometimes these don't work immediately for weird reasons, but I eventually make them work somehow.

At this point `/app/node_modules` is in an ideal state. But since `/app` is a synced folder and whatnot, `vagrant package` (which will be used below) will not capture the contents of `/app/node_modules`. So we move it to `/chcokr-node-modules`, which this repository's Vagrant file will move back into `/app/node_modules`.

```Bash
sudo rm -rf /chcokr-node-modules
sudo mkdir /chcokr-node-modules
shopt -s dotglob # This makes `*` include dotfiles.
sudo mv /app/node_modules/* /chcokr-node-modules/
```

Then I run the following script, which will ensure that the simple `vagrant ssh` command using default SSH key will work without an issue (see https://github.com/mitchellh/vagrant/issues/5186):

```Bash
wget https://raw.githubusercontent.com/mitchellh/vagrant/master/keys/vagrant.pub -O ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chown -R vagrant:vagrant ~/.ssh
```

Then I run the following script to clean out the box:

```Bash
# Apparently, this reduces the size of the box quite effectively.
# Thanks https://scotch.io/tutorials/how-to-create-a-vagrant-base-box-from-an-existing-one
sudo dd if=/dev/zero of=/EMPTY bs=1M
sudo rm -f /EMPTY

sudo rm -rf /app/dist
sudo rm -rf /app/node_modules
sudo apt-get clean
sudo npm cache clean
history -c
```

Then I capture the box using `vagrant package`, and `vagrant destroy` the current VM.

Then I `vagrant up` using this repository's `Vagrantfile` (with the box name set to the new box obtained just now - using `vagrant box add`), and `vagrant ssh` into the new VM.

Then I really, really make sure I can run `npm start` and `npm run build` inside `/app`.

Then I `exit` from the box, and publish the box on Atlas.

Then I update this repo's `README` and `Vagrantfile` to the right starter version. I also make sure the ubuntu, node.js and npm versions are correct.