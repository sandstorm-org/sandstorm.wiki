## About this page

This page contains a partial list of security issues that have not affected web apps when they run in Sandstorm -- typically because of the hardening we do to apps, or because of the hardening we do against the attack surface of the Linux kernel. The purpose is to demonstrate that our [security practices](https://docs.sandstorm.io/en/latest/developing/security-practices/) provide some degree of useful protection in the face of real-world vulnerabilities.

A few notes first:

* Security is risk-management, not binary. No software, Sandstorm included, will ever protect all user data from all bugs in all programs. But, raising barriers to a successful attack means fewer successful attacks will occur, which is obviously valuable. Sandstorm aims to reduce the risk of attack by an order of magnitude or more.
* Most real-world attacks do not involve novel new techniques or genius insights. Instead, attackers exploit the sad reality that most developers simply don't think carefully about their code. Developers often concern themselves primarily with making their code work in the common case; few developers ask themselves: "What is every possible path this code could take?" As a result, most apps are simply full of security bugs, and anyone looking for bugs in a particular app will find many in short order. Sandstorm therefore aims to (1) mitigate common app bugs, and (2) confine the damage caused by bugs it can't mitigate.
* Of course, Sandstorm itself could be buggy, but Sandstorm is written by security nerds -- the kind of people who do ask themselves "What is every possible path this code could take?" Moreover, we plan to commission an outside security review before version 1.0. Hopefully, the chance of bugs in Sandstorm is much less than the chance of bugs in an average app.

## Linux

## Apps

### Roundcube

* [CVE-2015-5381](https://security-tracker.debian.org/tracker/CVE-2015-5381): Reflected cross-site scripting.
    * Mitigated by [wildcard hosts](https://docs.sandstorm.io/en/latest/administering/wildcard/). Could still be a problem if the user leaks their one-time-use session subdomain to an attacker by e.g. a Referrer header. We can look into [Referrer policy](https://w3c.github.io/webappsec/specs/referrer-policy/) to avoid that.
* [CVE-2015-5382](https://security-tracker.debian.org/tracker/CVE-2015-5382): Reading arbitrary files on the filesystem.
    * This issue appears to be a privilege escalation bug, where one user can read data owned by another user. Mitigated by one instance per user.
* [CVE-2015-5385](https://security-tracker.debian.org/tracker/CVE-2015-5383): Log data leakage.
    * This issue appears to be a privilege escalation bug, where one user can read data owned by another user. Mitigated by one instance per user.