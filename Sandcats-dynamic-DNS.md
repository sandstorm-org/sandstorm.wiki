# About Sandcats.io

Sandcats.io is a free-of-cost dynamic DNS service run by the Sandstorm development team.

The purpose is to help people who run their own server have a working hostname so they can run a server without having to think hard about DNS. People who use Sandcats get a free domain name like _username.sandcats.io_ that points at the Sandstorm install that they control.

Sandcats is a totally optional part of running your own Sandstorm instance.

# Features

Sandcats is **integrated into the Sandstorm installer** so that when you install Sandstorm, you get working DNS, including wildcard DNS.

The Sandcats backend is **free, open source software** under the Apache License 2.0; you can [view and participate in the project](https://github.com/sandstorm-io/sandcats).

Sandcats integrates **60-second** latency for dynamic DNS configuration via a custom UDP protocol to detect IP address changes. To achieve this low latency, when Sandcats integration is enabled, your Sandstorm server sends a UDP ping message to the central Sandcats service every 60 seconds.

Sandcats uses **HTTPS client certificates** for authentication, which Sandstorm (and the install script) manage for users. You can find these certificates under `/opt/sandstorm/var/sandcats` by default.

You can **recover a domain** by using the Sandstorm installer and typing `help` at the Sandstorm prompts.

# Contact us for help

If you have more questions, or are having trouble, email:

support@sandstorm.io