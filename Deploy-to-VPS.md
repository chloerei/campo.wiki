Assuming you have read [[Deploy to Vagrant]] before.

## Buy VPS

You need to buy a VPS to deploy campo. Two options here:

1. Linode referral link by Rei https://www.linode.com/?r=ae2ac95980b5d7318ccd6daf7ca16aad3efb1118
2. Digitalocean referral link by Rei https://www.digitalocean.com/?refcode=d8d2d46dd664

Campo require a least 1 GB memory, recommend Ubuntu 12.04 LTS, or you need to write your own deploy script.

## Prepare user account

For auto deploy, we need to prepare two user account in your VPS:

1. `root` user, we need root permission for provisioning. you can disable root login after `cap [staging] provision` have done.
2. A deploy user, for example named `deploy`. if your want to disable root access later, remember to add this user to `sudo` group, or you will not able to accee root permission again.

## Edit production deploy config

Edit `config/deploy.rb`, change `:repo_url` for you repo.

Edit `config/deploy/production.rb`, add your server specific config here, a minimized config will looks like this:

```ruby
server 'YOU_DOMAIN_OR_IP', user: 'DEPLOY_USER', roles: %w{web app db}
```

## Execute deploy

Run in console:

```
cap production provision # you can disable root access after this step
cap production deploy:upload_config # edit your app config in /var/www/campo/shared/config/*.yml
cap production deploy # done!
```

Open browser, visit your domain or ip of server, you will see Campo is running.

## Update deploy

Push your code to git repo, and run:

```
cap production deploy
```

Enjoy!

You will want to see [[Settings]] next step.