## About this page

This page contains a partial list of security issues that have not affected web apps when they run in Sandstorm -- typically because of the hardening we do to apps, or because of the hardening we do against the attack surface of the Linux kernel. The purpose is to demonstrate that our [security practices](https://docs.sandstorm.io/en/latest/developing/security-practices/) provide some degree of useful protection in the face of real-world vulnerabilities.

A few notes first:

* Security is risk-management, not binary. Sandstorm hardening won't ever protect all user data from all bugs in all programs.
* Sandstorm could be a new weak link in your security! We hope not -- we try to be careful when building Sandstorm features by programming defensively and using all the knowledge we have to avoid introducing security-critical bugs into Sandstorm, but we also know that our own opinion isn't enough. We intend to have an external team perform a security audit before we declare Sandstorm ready for 1.0.

## Linux

## Apps

### Roundcube

* [CVE-2015-5381](https://security-tracker.debian.org/tracker/CVE-2015-5381): Reflected cross-site scripting.
    * Mitigated by [wildcard hosts](https://docs.sandstorm.io/en/latest/administering/wildcard/). Could still be a problem if the user leaks their one-time-use session subdomain to an attacker by e.g. a Referrer header. We can look into [Referrer policy](https://w3c.github.io/webappsec/specs/referrer-policy/) to avoid that.
* [CVE-2015-5382](https://security-tracker.debian.org/tracker/CVE-2015-5382): Reading arbitrary files on the filesystem.
    * This issue appears to be a privilege escalation bug, where one user can read data owned by another user. Mitigated by one instance per user.
* [CVE-2015-5385](https://security-tracker.debian.org/tracker/CVE-2015-5383): Log data leakage.
    * This issue appears to be a privilege escalation bug, where one user can read data owned by another user. Mitigated by one instance per user.