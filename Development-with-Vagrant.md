It's recommend to use [vagrant](http://www.vagrantup.com/) to setup develop environment, it can separate your host machine from all develpement denpendency and keep your OS clean. If you don't care about this, read [[Development without vagrant]].

## Install Vagrant

Download and install Vagrant for your OS in http://www.vagrantup.com/downloads.html .

NOTICE:

For performance reason, vagrant machine require nfs service (http://docs.vagrantup.com/v2/synced-folders/nfs.html). You must install nfs service in your host machine:

- Mac, already installed, nothing to do.
- Linux, `apt-get install nfs-kernel-server` for ubuntu, or depends on your distro.
- Windows, not support nfs, vagrant will ignore it, that mean development performance in windows will be slow.

## Install VirtualBox

Download and install VirtualBox for your OS in https://www.virtualbox.org/wiki/Downloads .

## Clone Source Code

Assuming you have installed git, or you will want to read https://help.github.com/articles/set-up-git .

Run this command(after `$`) in your workspace directory:

```
~ $ git clone git@github.com:chloerei/campo.git
```

After clone done, campo source code will be store in `campo/` directory.

## Boot Vagrant

Enter `campo/` directory and boot vagrant machine:

```
~ $ cd campo
~/campo $ vagrant up dev
```

If you simply run `vagrant up`, two virtual machin - a dev machine and a web machine will be boot. Web machine is prepare for deployment test, not need now.

The first time to boot up vagrant machine will take a lot of time to download system image, and install all dependencies. Please wait the process to be done.(tea hour)

## Start Server

After `vagrant up`, run this command to login vagrant machine:

```
~/campo $ vagrant ssh
```

Then you will see welcome message from guest machine. Enter the project directory:

```
vagrant@vagrant-dev:~$ cd /vagrant
```

`/vagrant` directory in guest machine is sync with `campo/` directory in host machine.

Start rails server:

```
vagrant@vagrant-dev:/vagrant$ rails s
```

Then open browser in host machine, visit [http://192.168.33.10:3000](http://192.168.33.10:3000), you will see campo is running.

## Coding, commit and push

You can start edit any file in host machine, changes will be sync to guest machine, and rails server will know the changes.

Think of `vagrant ssh` as a special console, which prepare all development dependencies.

Coding with you favorite editor in host machine, commit and push like other projects.