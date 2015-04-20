# Frequently Asked Questions from people running their own Sandstorm

One way to use Sandstorm is to run the software on your own server.

## Why can't I access Sandstorm from the Internet, even though the server is running?

If your `sandstorm.conf` looks like this:

```
SERVER_USER=sandstorm
PORT=6080
MONGO_PORT=6081
BIND_IP=127.0.0.1
BASE_URL=http://mydomain.com:6080
WILDCARD_HOST=*.mydomain.com:6080
MAIL_URL=
UPDATE_CHANNEL=dev
```

then you need to change the `BIND_IP` value to `0.0.0.0`.

(To be pedantic, this the unspecified IPv4 address. For IPv6 compatibility, you may want  `::` instead. I haven't tested this yet.)

## What are the minimum hardware requirements?

You'll need an **amd64** (aka x86_64) computer with about 1GB of RAM and 5 GB of disk space. You can probably get away with less, but I wouldn't advise it.

Using a virtual machine from Amazon EC2, Google Compute Engine, Linode, Digital Ocean, etc., is fine; just make sure you have a recent Linux kernel. Ubuntu 14.04 is an easy and good choice of base operating system.

## Why do I have to log in through Google or Github? Doesn't that defeat the point of the IndieWeb?

In short, because we actually think this is the most secure option we can provide right now, though we want to do better eventually.

A note about when and why we think security is important:

* It's a design goal for us that self-hosted servers be as secure as possible.

* For a development instance only accessible to `localhost`, login security may not be particularly important. There's discussion of how to move forward [on this GitHub issue](https://github.com/sandstorm-io/sandstorm/issues/150).

* For Sandstorm instances maintained for public use, such as the Sandstorm alpha site, we believe account security is essential.

Passwords have a lot of problems. People choose bad passwords. People -- even smart people -- are often fooled by well-crafted phishing attacks. And, of course, people regularly forget their passwords. In order to deal with these threats, we believe that any password-based login system for Sandstorm must, at the very least, support two-factor authentication and be backed by a human security team who can respond to hijackings. There must also be an automated password reset mechanism which must be well-designed and monitored to avoid attacks. Unfortunately, we don't have these things yet. Moreover, we don't believe that building a secure password login system is the best way for Sandstorm to deliver something interesting to the ecosystem.

Another problem with password login is that it makes federation more complicated. When you federate with your friend's server, how does it authenticate you? Not by password, obviously. Perhaps by OpenID or OAuth, but that is again a thing we would need to implement.

For now, by relying on Google and Github for login, we get top-notch security and straightforward federated authentication with very little work. This lets Sandstorm be focused on what it's good at. (We could add Twitter, Facebook, etc. login as well, but we are worried about people forgetting which one they used and ending up with multiple accounts.)

We don't want things to stay this way forever. One way to address this is by building GPG login so you can create an account based on your public key. We're tracking that in [this issue](https://github.com/sandstorm-io/sandstorm/issues/220).

## Why do I see an error when I try to launch an app, even when the Sandstorm interface works fine?

When Sandstorm seems to be working fine, you might find that launching an instance of an app (in Sandstorm terms, a "grain") gives you a browser error window. For example you might see this error screen:

![Unable to resolve, screenshot in Chromium](http://rose.makesad.us/~paulproteus/tmp/unable-to-resolve.png)

even when the app management interface seems to work fine:

![Skinny Sandstorm admin interface, showing your app instance](http://rose.makesad.us/~paulproteus/tmp/works-fine.png)

The issue here is that Sandstorm runs each app on a unique, temporary subdomain, so you need to have wildcard DNS set up properly. See also [this issue in our repository](https://github.com/sandstorm-io/sandstorm/issues/114).