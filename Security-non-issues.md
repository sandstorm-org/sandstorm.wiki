## About this page

This page contains a partial list of security issues that have not affected web apps when they run in Sandstorm -- typically because of the hardening we do to apps, or because of the hardening we do against the attack surface of the Linux kernel. The purpose is to demonstrate that our [security practices](https://docs.sandstorm.io/en/latest/developing/security-practices/) provide some degree of useful protection in the face of real-world vulnerabilities.

A few notes first:

* Security is risk-management, not binary. No software, Sandstorm included, will ever protect all user data from all bugs in all programs. But, raising barriers to a successful attack means fewer successful attacks will occur, which is obviously valuable. Sandstorm aims to reduce the risk of attack by an order of magnitude or more.
* Most real-world attacks do not involve novel new techniques or genius insights. Instead, attackers exploit the sad reality that most developers simply don't think carefully about their code. Developers often concern themselves primarily with making their code work in the common case; few developers ask themselves: "What is every possible path this code could take?" As a result, most apps are simply full of security bugs, and anyone looking for bugs in a particular app will find many in short order. Sandstorm therefore aims to (1) mitigate common app bugs, and (2) confine the damage caused by bugs it can't mitigate.
* Of course, Sandstorm itself could be buggy, but Sandstorm is written by security nerds -- the kind of people who do ask themselves "What is every possible path this code could take?" Moreover, we plan to commission an outside security review before version 1.0. Hopefully, the chance of bugs in Sandstorm is much less than the chance of bugs in an average app.

## Apps

Sandstorm's model of fine-grained isolation and other techniques has defended against many bugs found in apps.

### Etherpad

On Sandstorm, every Etherpad instance hosts only a single document. Only users with whom that document has been shared (with at least read access) are able to interact with the Etherpad instance in any way. Therefore, it is nearly impossible for Etherpad to have a significant security issue on Sandstorm: in order to exploit the issue against a particular document, you would already have to have access to that document, probably making the vulnerability moot. The only plausible security issues are: (a) vulnerabilities allowing escalation of read-only privileges to edit privileges, and (b) vulnerabilities allowing a user to tamper with the edit history, e.g. to make their edits appear to be attributed to someone else. Both of these would be relatively minor issues.

Etherpad has had actual bugs that have been mitigated on Sandstorm:

* [CVE-2015-3297](http://www.openwall.com/lists/oss-security/2015/04/12/1), [4085](http://www.openwall.com/lists/oss-security/2015/05/26/3): Path injection bugs could allow remotely dumping arbitrary files from the server's filesystem, including the Etherpad database, leaking pad contents and user credentials (session tokens). As described above, leaking pad contents doesn't matter on Sandstorm (the attacker already necessarily had access). Leaking session tokens could normally allow impersonation of other users, but on Sandstorm Etehrpad relies on Sandstorm for authentication, and only uses session tokens to disambiguate anonymous users. Thus, on Sandstorm, this bug could be exploited to allow one user with edit access to impersonate some other anonymous user (forging edit history), but not to impersonate a logged-in user.

* [CVE-2015-2298](http://www.openwall.com/lists/oss-security/2015/03/15/3): Due to a malformed database query, a request to export a pad by ID would in fact return contents of all pads on the server which had the specified ID as a substring of their own. Thus, all pads on the server could be dumped by specifying a series of one-character IDs (or maybe in a single query with an empty ID). This bug is irrelevant on Sandstorm because each Etherpad instance on Sandstorm hosts only a single document and people who have not been given read access to that document cannot interact with the instance at all.

### Roundcube

* [CVE-2015-5381](https://security-tracker.debian.org/tracker/CVE-2015-5381): Reflected cross-site scripting.
    * Mitigated by [wildcard hosts](https://docs.sandstorm.io/en/latest/administering/wildcard/). Could still be a problem if the user leaks their one-time-use session subdomain to an attacker by e.g. a Referrer header. We can look into [Referrer policy](https://w3c.github.io/webappsec/specs/referrer-policy/) to avoid that.
* [CVE-2015-5382](https://security-tracker.debian.org/tracker/CVE-2015-5382): Reading arbitrary files on the filesystem.
    * This issue appears to be a privilege escalation bug, where one user can read data owned by another user. Mitigated by one instance per user.
* [CVE-2015-5385](https://security-tracker.debian.org/tracker/CVE-2015-5383): Log data leakage.
    * This issue appears to be a privilege escalation bug, where one user can read data owned by another user. Mitigated by one instance per user.

## Linux kernel

The Linux kernel has had many bugs that could allow any local process to gain root privileges or otherwise bypass security rules. Sandstorm blocks most of these vulnerabilities by virtue of its [server-side sandbox](https://docs.sandstorm.io/en/latest/developing/security-practices/#server-sandboxing) which disables much of the Linux kernel API thereby reducing the surface of attack only to core, well-reviewed functionality.

Some bugs blocked include:

* CVE-2013-1956, 1957, 1958, 1959, 1979, CVE-2014-4014, 7970, 7975, etc.: The introduction of unprivileged user namespaces lead to a huge increase in the attack surface available to unprivileged users by giving such users legitimate access to previously root-only system calls like `mount()`. All of these CVEs are examples of security vulnerabilities due to introduction of user namespaces. Sandstorm uses user namespaces to set up its own sandbox, but then disallows the sandboxed app from creating its own nested namespaces.
* CVE-2014-0181: Passing a netlink socket as stdout/stderr of a setuid program could trick the program into performing privileged operations on the socket. Setuid binaries are disabled in the Sandstorm sandbox.
* CVE-2014-3690: Bug in `/dev/kvm` interface could cause DoS, blocked because Sandstorm apps do not have access to most of `/dev`.
* CVE-2014-4699: A bug in `ptrace()` could allow privilege escalation. Sandstorm disables `ptrace()` inside the sandbox.
* CVE-2015-3290, 5157: Bugs in the kernel's non-maskable interrupt handling allowed privilege escalation. Can't be exploited on Sandstorm because the `modify_ldt()` system call is blocked.
