It's recommend to use [vagrant](http://www.vagrantup.com/) to setup develop environment, it can separate your host machine from all develpement denpendency and keep your OS clean. If you don't care about this, read [[Development without vagrant]].

## 1. Install Vagrant

Download and install Vagrant for your OS in http://www.vagrantup.com/downloads.html .

## 2. Install VirtualBox

Download and install VirtualBox for your OS in https://www.virtualbox.org/wiki/Downloads .

## 3. Clone Source Code

Assuming you have installed git, or you will want to read https://help.github.com/articles/set-up-git .

Run this command(after `$`) in your workspace directory:

```
~ $ git clone git@github.com:chloerei/campo.git
```

After clone done, campo source code will be store in `campo/` directory.

## 4. Boot Vagrant

Enter `campo/` directory and boot vagrant machine:

```
~ $ cd campo
~/campo $ vagrant up dev
```

If you simply run `vagrant up`, two virtual machin - a dev machine and a web machine will be boot. Web machine is prepare for deployment test, not need now.

The first time to boot up vagrant machine will take a lot of time to download system image, and install all dependencies. Please wait the process to be done.(tea hour)

## 5. Start Server

After `vagrant up`, run this command to login vagrant machine:

```
~/campo $ vagrant ssh
```

Then you will see welcome message from guest machine. Enter the project directory:

```
vagrant@vagrant-dev:~$ cd /vagrant
```

`/vagrant` directory in guest machine is sync with `campo/` directory in host machine.

Start railse server:

```
vagrant@vagrant-dev:/vagrant$ rails s
```

Then open browser in host machine, type url [http://localhost:3000](http://localhost:3000), you will see campo is running.

## 6. Guard for livereload

Open another console, run this command:

```
$ cd campo/
~/campo $ vagrant ssh
vagrant@vagrant-dev:/vagrant$ guard start
```

It will enable livereload feature, when your change any file effects site's view, browser will auto reload the page.

## 7. Coding, commit and push

You can start edit any file in host machine, changes will be sync to guest machine, and rails server will know the changes.

Think of `vagrant ssh` as a special console, which prepare all development dependencies.

Coding with you favorite editor in host machine, commit and push like other projects.