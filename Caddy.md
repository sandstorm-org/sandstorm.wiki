# This is a WIP sorry for dust

Caddy is a web server written in Go. It is known for being simple to install, and has batteries included. It won't hurt to look over the [documentiation](https://caddyserver.com/docs/) but here I'm going to give us a "quick start" as it pertains to Sandstorm. I will say that while I did have frustrations in the process of figuring this out, it was less than with Nginx.

Batteries include very useful things like load balancing. That sounds like overkill but it's actually useful for us. They also include things like automatic HTTPS and Let's Encrypt, which are very cool but only get in our way for Sandstorm development, so we disable them.

Caddy is known for being "fast enough" but not quite as fast as Nginx. This is no problem for Sandstorm. Easy is what we're going for, even for developers.

# Installation

You can install in `setup.sh` like Nginx:

```
apt install caddy
service caddy stop
systemctl disable caddy
```

If you want a more updated version, you can look at options [here](https://caddyserver.com/docs/install) appropriate for `build.sh` or `setup.sh`.

# Configuration

## `Caddyfile`

For Sandstorm, we will configure Caddy with what's called a `Caddyfile`. (Other config options offered by Caddy include an admin json API [for some reason] and mere command line options for common use cases)

Here's a basic `Caddyfile` that works for Sandstorm:
```
# This is the "global options block". Certain options only belong here.
{
	# Caddy by default supports https (and even handles ACME certs). For our
	# purposes this is annoying at best.
	auto_https off

	# The admin API would let you edit this config over http (!) at localhost:2019
	# Sandstorm presumably wouldn't allow outside requests to hit it but who knows.
	admin off
}
```

Again, for your specific needs, you will likely want to consult the [documentiation](https://caddyserver.com/docs/).

For this example, we will place the `Caddyfile` in the `.sandstorm` directory, but you can put it anywhere.

## `launcher.sh`

You'll see above that Caddy lets you change the config via an admin API. By default it saves the config to a file in the user directory's config directory. This is one of the reasons for the 

ALso saving certs.

# Future ideas

## Vagrant-SPK

If we decide that it's useful, we can update `vagrant-spk` to use this instead of Nginx.

Perhaps we'll want the `Caddyfile` in the `service-configs` directory, but unlike Nginx I don't think we'll need a separate `mime.types` file.

## Turning off "persist"

One global option we could add is turning off "persisting" configs.

```
persist_config off
```

This appears to be unavailable in Debian Bookworm, but if you use a newer version it might be worth considering.

This setting would stop Caddy from wanting to save the admin API config to disk (see above). Since we use the "fake home" trick anyway, this would amount to one less log entry for us. Still if we could _also_ stop Caddy from wanting to save the cert, perhaps we could do away with the "fake home" hack. Something to consider.