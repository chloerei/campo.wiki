Assuming you have read [[Development with Vagrant]] before.

Campo's Vagrantfile define two virtual machines, one for development, one for deployment. It's better to test deployment in vagrant - it's fast and free.

## Boot Vagrant

Run in console:

```
~/campo $ vagrant up web
```

It will copy a clean machine image, and boot it up, without install any denpency yet, like a vps.

## SSH forward agent

Before login to virtual machine, we need to prepare ssh-key chain. For more SSH forward agent knowledge, read https://help.github.com/articles/using-ssh-agent-forwarding .

Run in console:

```
$ ssh-add
$ ssh-add ~/.vagrant.d/insecure_private_key
```

First line command allow us use personal ssh key to access github.com, second line command allow us use vagrant default ssh key to access vagrant web machine through dev machine.

Workflow looks like:

```
host -> dev machine -> web machine(by vagrant default key) -> github.com(by persional key)
```

## Login dev machine

Run in console:

```
~/campo $ vagrant ssh
```

## Provision web machin

Run in dev machine's console:

```
vagrant@vagrant-dev $ cd /vagrant
vagrant@vagrant-dev/vagrant $ cap vagrant_web provision
```

It will remote control web machine to install all dependency, and upload some service init script.

## Upload config file

After provision doen, now upload campo's config file example to web machine:

```
vagrant@vagrant-dev/vagrant $ cap vagrant_web deploy:upload_config
```

It upload three config files(database.yml, config.yml, secrets.yml) to web machine's `/var/www/campo` directory. You can edit this file through ssh connecnt `ssh 192.168.33.10`, or continue to nexy step.

NOTICE: for security reason, you need to change secret key in secrets.yml file in production enviroment. 

## Delop application

Run this command:

```
vagrant@vagrant-dev/vagrant $ cap vagrant_web deploy
```

It will auto login web machine, clone codes from git repo, create app directory, link config file, start app server.

Open browser in host machine, type http://192.168.33.10 , campo should be running there.

## Config deploy script

Deployment actions can be change by editing `config/deploy.rb`. And provision actions is define in `lib/capistrano/tasks/provision.rake`.

More knowledge for `cap`, please read http://capistranorb.com/ .