Caddy is a web server written in Go. It is known for being simple to install, and has batteries included.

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

...