Sandstorm Office Hours
===

### Tuesday 14 April 2020 at 9pm eastern, 8pm central

Video link: https://meet.jit.si/sandstorm-officehours

Dial-in: +1.512.402.2718 
PIN: 2507 5754 58#

[Previous meeting notes](https://github.com/sandstorm-io/sandstorm/wiki/Office-Hours).

---

# Attendees

* Ian Denhardt
* Adam Bliss

## Agenda

* What is everyone working on?

# Notes

## What are we working on?

### Adam

Busy with parenting

### Ian

* LD_PRELOAD library for filesystem stuff
    * Fuse would be better for compatibility, but too much attack surface.
* More work on web-publishing driver app
* Fixed crash in sandstorm-http-bridge reported on the mailing list:
    * https://github.com/sandstorm-io/sandstorm/pull/3292
    * Needed to use kj::refcounted to allocate an object inheriting kj::Refcounted. Would be nice if this could be made type-safe somehow, but I'm not sure how to pull that off.

## Next Meeting
