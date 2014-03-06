A setup scirpt for ubuntu is put in `bin/setup.sh`, it will install a lot of package in your system. If you don't want to mess up your system, see [[Development with Vagrant]] instead of this page.

run in console:

```
~/campo $ ./bin/setup.sh
```

If you are no using ubuntu, check the content of script to see how to prepare development on you system.

After install, start Rails server:

```
~/campo $ rake db:create
~/campo $ rake db:migrate
~/campo $ rails s
```

Open browser, visit [http://localhost:3000](http://localhost:3000) .