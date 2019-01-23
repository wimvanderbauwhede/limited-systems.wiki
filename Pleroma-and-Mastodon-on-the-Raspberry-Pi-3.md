# Pleroma and Mastodon on the Raspberry Pi 3

This is a little guide a wrote for myself when setting up Pleroma and Mastodon on my Raspberry Pi 3. 

The Raspberry Pi is a very popular Arm-based system that runs Linux. It has a quad-core Arm Cortex-A53 CPU and 1GB or memory.

![Raspberry Pi 3 board](https://github.com/wimvanderbauwhede/limited-systems/blob/master/raspberry-pi-3.jpg)

## Summary

* Update: I have stopped running Mastodon on my Pi as it needs too much memory, I only run Pleroma now. So this tutorial is only kept up-to-date for Pleroma.
* Setting up Pleroma is straightforward, but the [info on the repo page](https://git.pleroma.social/pleroma/pleroma) is rather terse, I followed [this guide](https://git.pleroma.social/pleroma/pleroma/wikis/Pleroma%E3%81%AE%E5%85%A5%E3%82%8C%E6%96%B9). It is in Japanese but you can copy and paste the commands. For Pleroma you need Elixir, and the instructions for installing it on the Pi are [here](https://www.erlang-solutions.com/blog/installing-elixir-on-a-raspberry-pi-the-easy-way.html).
* There is also [this guide for installing on Debian/Ubuntu](https://git.pleroma.social/pleroma/pleroma/wikis/Installing%20on%20debian%20based%20distributions).
* Setting up Mastodon following the documentation is also straightforward. I used the instructions below to install Rails and PostgreSQL on the Pi and [the official Mastodon production guide](https://github.com/tootsuite/documentation/blob/master/Running-Mastodon/Production-guide.md) to install Mastodon. 
* One point to note: you need extra swap for Mastodon, I increased it to 256MB.
* Usually you would set up and test Mastodon or Pleroma on a local port as a first step. 
* But Mastodon and Pleroma only federate if you have a proper domain for your instance, and most ISPs don't allow that for ordinary users. So you need to arrange some form of dynamic DNS. I used [FreeMyIP](http://freemyip.com/), see below.
* Typically your home router will have a firewall, so you'll have to make sure people can talk to it from the outside.  If you have an Apple Airport this is very easy using the Airport Utility.
* You need to sort out encryption certificates for your domain, I used [LetsEncrypt](https://letsencrypt.org/), see below.
* I use a different subdomain for Mastodon and Pleroma, each with their own certificates. Because I have only one external IP address I can't run both at the same time.

## Getting started on the Raspberry Pi 3

The easiest way to get started is to connect a display, keyboard and mouse. The Pi will boot straight in to a graphical desktop. It will also automatically find your WiFi. You can then do some basic admin like [enabling VNC](https://www.raspberrypi.org/documentation/remote-access/vnc/), setting up wired Ethernet access and creating extra accounts.

Make sure that the Raspbian on your Pi is up-to-date:

```bash
    $ sudo apt-get update
    $ sudo apt-get dist-upgrade
```
At the time of writing (2019-01-05), after doing this, the distro is Stretch:

```bash
    $ cat /etc/os-release
    PRETTY_NAME="Raspbian GNU/Linux 9 (stretch)"
```

The Linux kernel is now:

```bash
    Linux 4.14.79-v7+ #1159 SMP Sun Nov 4 17:50:20 GMT 2018 armv7l
```
This is advertised on log in or you can run `uname -a` to get this information.

### Increasing swap space

Mastodon requires a lot of memory, so I had to increase the swap space to 256MB. This is very easy: edit `/etc/dphys-swapfile` to set `CONF_SWAPSIZE=256`, then restart the service:
```bash
/etc/init.d/dphys-swapfile restart
```

### Accounts

Apart from the default `pi` account, which I only use for VNC access, I created three other accounts:

- `pleroma`: to run Pleroma, no SSH access allowed
- `mastodon`: to run Mastodon, no SSH access allowed
- `wim`: for SSH access, I use key-based access

Edit `/etc/ssh/sshd_config`:

```
AllowUsers wim
DenyUsers pi pleroma mastodon
```
```bash
$ sudo systemctl restart ssh
```
I allowed all three `sudo` access for convenience.

### IP Setup for wired access

If it is for some reason not possible to create a fixed IP for WiFi access to your Pi you can use wired access. I set up the `eth0` interface with a fixed IP of `192.168.x.y`.

```bash
dhcpcd.conf:static ip_address=192.168.x.y/24
hosts:192.168.x.y	rpi
hosts:192.168.x.y	rpi.limited.systems
```

## Installing Pleroma

### Installing Elixir

For Pleroma you need Elixir, and the instructions for installing it on the Pi are [here](https://www.erlang-solutions.com/blog/installing-elixir-on-a-raspberry-pi-the-easy-way.html)

The Elixir version is the latest version offered by [Erlang Solutions](https://www.erlang-solutions.com/resources/download.html):

```bash
    $ elixir -v
    Erlang/OTP 20 [erts-9.1.5] [source] [smp:4:4] [ds:4:4:10] [async-threads:10] [kernel-poll:false]

    Elixir 1.6.1 (compiled with OTP 19)
```
### Building Pleroma
The most recent Pleroma requires Elixir version 1.7 or newer. This is actually because of the [ex_doc](https://github.com/elixir-lang/ex_doc) dependency. To get around this, you need to make the following changes in `mix.exs`:

Change the Elixir version to match the version on the Pi:

        #elixir: "~> 1.7",
        elixir: "~> 1.6",

Changed the `ex_doc` version as per their documentation:

        #{:ex_doc, "~> 0.19", only: :dev, runtime: false},
        {:ex_doc, "~> 0.18.0", only: :dev, runtime: false},     


### Setting up Pleroma

Setting up Pleroma is also straightforward, but the [info on the repo page](https://git.pleroma.social/pleroma/) is rather terse, I followed [this guide](https://git.pleroma.social/pleroma/pleroma/wikis/Pleroma%E3%81%AE%E5%85%A5%E3%82%8C%E6%96%B9). 

* The configuration for Pleroma is, for development mode, in `config/dev.exs` which includes `config/dev.secret.exs` or, for production mode, `config/prod.exs` which includes `config/prod.secret.exs`. 
* To generate the secret key `secret_key_base` you can run the command
    ```bash
    pleroma@rpi:~/pleroma $ mix phx.gen.secret
    ```
    This will print a key which you can copy and paste into `  secret_key_base: "..."`  

* By default, Pleroma runs in development mode. To use production mode, 
    ```bash
    pleroma@rpi:~/pleroma MIX_ENV=prod mix phx.server
    ```

## Installing Mastodon

Setting up Mastodon following the documentation is straightforward. The Ruby version on the Pi is 2.3.3 and Mastodon requires 2.4 (and will soon require 2.5). To install Ruby 2.4, Rails and Postgresql follow these steps:

* Update the package database

      $ sudo apt-get upgrade

* Install Node

      $ sudo apt-get install nodejs

* Instal rbenv and Ruby 2.4

      $ sudo apt-get install rbenv ruby-build 
      $ echo 'eval "$(rbenv init -)"' >> ~/.bashrc

* Build ruby

      $ rbenv install --list                            
      $ MAKE_OPTS="-j 4" rbenv install 2.4.0           
      $ rbenv global 2.4.0                            

* Check that it works

      $ ruby --version
      => ruby 2.4.0p0 (2016-12-24 revision57164) [armv7l-linux-eabihf]
      $ which ruby
      => /home/pi/.rbenv/shims/ruby

* Install Rails
 
      $ gem install bundler
      $ gem install rails

* Install Postgresql

      $ sudo apt install postgresql libpq-dev postgresql-client postgresql-client-common -y

Then I used [the official Mastodon production guide](https://github.com/tootsuite/documentation/blob/master/Running-Mastodon/Production-guide.md) to install Mastodon. 

The problem I ran into is that you can't really try out Mastodon unless you have a domain with an SSL certificate for your instance. As long as that is not the case, you can use it on its local port (`3000` by default). So I point my browser at `10.0.x.y:3000` for testing.

Also, the guide says to edit the `.env.production` file. A few points there:

* My PostgreSQL database settings are a bit different from the guide:
    ```
    DB_HOST=localhost
    DB_USER=mastodon
    DB_NAME=mastodon
    DB_PASS=mastodon
    ```
* The comments in the `.env.production` file tell you how to generate a number of secret keys, you _must_ generate them, don't leave them blank!
* I have a single-user instance:
    ```
    SINGLE_USER_MODE=true
    ```
### Mastodon administration

I ran into some trouble with Mastodon and found the following to be very helpful:

#### Adding a user on command line

```bash
mastodon@rpi:~ $ RAILS_ENV=production bundle exec rails mastodon:add_user
```
```
Mastodon user ..., pwd ...
```

#### Confirming an email (because I never bothered to set up email support)

```bash
mastodon@rpi:~ $ USER_EMAIL='...@...' RAILS_ENV=production bundle exec rails mastodon:confirm_email
```

#### Reactivating a previously deleted user

Start Rails console:

```bash
mastodon@rpi:~ $ RAILS_ENV=production bundle exec rails c
```
In rails console:
```ruby
  account = Account.find_by(username: '...', domain: nil)
  account.suspended = false
  user = User.create!(email: '...@...', password: '...', account:   account)
  user.confirm
  account.save!
  user.save!
```

## Making your instance visible from the internet

To make the Pi visible from the internet, you need to open a hole in your firewall, usually this means on your WiFi router. 

### Change firewall settings

* I set the Pi WiFi internal IP to `10.0.x.y` fixed using the MAC address of the `wlan0` interface. The Pi will use this automatically.
* I opened port 443 (SSL) for the Pi

### Update Pi hosts file (optional)

* I added the fixed IP to `/etc/hosts`, this is actually not needed for Mastodon or Pleroma.

```bash
root@rpi:/etc# grep -r 10.0.x.y
hosts:10.0.x.y	rpi
hosts:10.0.x.y	rpi.limited.systems
```

## To get external IP and Dynamic DNS:

I use [freemyip.com](freemyip.com), I registered two subdomains, one for Mastodon and one for Pleroma. To bind the domain to the IP address of the Pi, I use a script with the following commands:

```bash
#!/usr/bin/env bash
# Find your external IP address
MY_IP=`dig +short myip.opendns.com @resolver1.opendns.com`
# Bind it to your domain
curl "https://freemyip.com/update?token=...&domain=...&myip=$MY_IP"
```

I created a service on the Pi to renew dynamic DNS, see the repo. 

So now you can access your Mastodon and Pleroma instances via these domains. But this is not good enough because you can't get an SSL certificate for this domain, you need to use a domain that you own for that purpose.

## Setting up a domain 

I used [Vidahost](https://www.vidahost.com/) as provider for my domain, but this should be similar for other providers. I bought the domain `limited.systems`.

I added the domain `rpi.limited.systems` as follows:

| Name | Type | Content |
| -------- | -------- | -------- | 
| limited.systems | NS | ns1.vhdns.net | 
| limited.systems | NS | ns2.vhdns.net | 
| limited.systems | A | 192.30.252.153 | 
| www.limited.systems | CNAME | 192.30.252.153 | 
| rpi.limited.systems | CNAME | ... | 
| pynq.limited.systems | CNAME | ... | 

The `A` and `www.` `CNAME` records point to GitHub.com, this was something I needed while I was setting up the domains.

## Getting an SSL certificate

Like almost everybody else nowadays, I use LetsEncrypt. 

### Encryption via LetsEncrypt

I installed the `letsencrypt` tool, shut down `nginx` and generated a certificate for my domains. 

```bash
  $ sudo apt-get install letsencrypt
  $ service nginx stop
  $ letsencrypt certonly --standalone -d rpi.limited.systems
  $ letsencrypt certonly --standalone -d pynq.limited.systems
```

* NOTE: for Mastodon, please see the [Production Guide](https://github.com/tootsuite/documentation/blob/master/Running-Mastodon/Production-guide.md#lets-encrypt) for full details.

## Running Mastodon or Pleroma

With the above setup, there is one external IP address shared by the two instances, Mastodon on [rpi.limited.systems](https://rpi.limited.systems) and Pleroma on [pynq.limited.systems](https://pynq.limited.systems). So you have to select one of them. This is easily done by having a separate nginx config file for each of them. 

* My Mastodon nginx config is almost identical to the [one in the guide](https://github.com/tootsuite/documentation/blob/master/Running-Mastodon/Production-guide.md#nginx-configuration), except for the `server_name` and the port used for the streaming API, which I changed to `4042`. I also changed this port number in `/etc/systemd/system/mastodon-streaming.service`.
* My Pleroma nginx config is almost identical to the [one in the guide](https://git.pleroma.social/pleroma/pleroma/wikis/Pleroma%E3%81%AE%E5%85%A5%E3%82%8C%E6%96%B9#pleroma%E3%81%AE%E8%A8%AD%E5%AE%9A), except for the `server_name` and the `location /` entry:
   ```
   location / {
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_pass http://127.0.0.1:4000;
    }
    ```
* Both of these go in `/etc/nginx/sites-enabled/`.

## Final Note

My Raspberry Pi is switched off most of the time so the instance urls will most likely not work. 

