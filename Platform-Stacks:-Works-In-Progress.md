When creating or porting a sandstorm app, we usually rely on various common services such as nginx, mysql, etc that the app requires. Given Sandstorm's restrictive environment (single user, `/var/` home directory, etc), these services usually don't work out of the box. When we do figure out how to get them to work, we try to put them into a pre-baked set of scripts called a [Platform Stack](https://docs.sandstorm.io/en/latest/vagrant-spk/platform-stacks/).

Sometimes, we get part of the way there. Either the developer had to move on to something else, or they found a workaround with an alternative service. In such a case it's still worth documenting what we've figured out so far, so that it can benefit the next person who tries the same. This page should contain abandoned (if temporarily) Works-In-Progress of porting these various services.

# Apache

