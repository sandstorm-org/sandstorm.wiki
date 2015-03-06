# Warning: vaporware

This page describes documentation for a tool that does not yet exist. If you want a real porting guide, please read through the [Porting guide](Porting-Guide).

# About vagrant-spk

`vagrant-spk` is a tool that makes it easy to take a PHP/MySQL-based web application that runs on Linux and make a Sandstorm package from it. It is called `vagrant-spk` because it relies on Vagrant, a tool that makes it (supposedly) easy to create virtual Linux systems.

`vagrant-spk` emphasizes:

* **Clear process**: This documentation should serve as a clear guide for how to package an app for Sandstorm. The purpose of each step should be clear, and it should be easy to debug problems.
* **Support for many platforms**: Packaging an app for Sandstorm with `vagrant-spk` should work properly on Windows, Mac, and Linux.
* **Useful defaults, with deviation possible**: If the tooling can choose a default that is likely to work for people, it does so; it also documents how to make a different choice if you have to.
* **Re-usability**: The work that you do to package the app should be usable by other people, and it should be useful to you when you need to upgrade the app to its latest version.
* **Humility**: `vagrant-spk` is a convenience tool, but nothing in it a _core_ part of Sandstorm. Therefore, if other people come up with a better tool for creating SPKs, it will be possible for that future tool to take over the ecosystem.

To package an app for Sandstorm with `vagrant-spk`, you will need to follow these steps:

* Install `vagrant-spk`, so that it is on your $PATH.
* Install Vagrant on your system.
* Run `vagrant-spk init` within the app's main source tree, to create template files that will be used by the packaging.
* Get your app ready for the Sandstorm sandbox. This will mean ensuring the app runs properly at all.
* Run `vagrant-spk dev` to verify if the app runs within Sandstorm. If not, loop back to "Get your app ready".
* Run `vagrant-spk pack` to create an SPK file, containing your app and all its dependencies.
* Distribute your SPK file to yourself (on your own Sandstorm instance) and (optionally) add it to the Sandstorm App List.
* Optional, but recommended: Push the files created by `vagrant-spk` into version control.

Right now, `vagrant-spk` is built with PHP/MySQL apps in mind. We hope to enhance it over time to work for a wider variety of apps.

The rest of this document shows how to package a sample PHP/MySQL app for Sandstorm, using `vagrant-spk`.

# Install Vagrant

To use `vagrant-spk`, you need to have Vagrant available on your system. To find out if you have Vagrant, open a terminal or command prompt, and type:

```
vagrant --version
```

into the prompt, and press enter. If you see a version number, like:

```
Vagrant 1.6.5
```

then you are good to go! If you see a message like:

```
command not found: vagrant
```

then you will need to install Vagrant. (Note that installing Vagrant also installs VirtualBox; this fact should be transparent to you, and you hopefully will never need to know this, but now you know, just in case.)

To do that, visit the [Vagrant website](https://www.vagrantup.com/), click "Download", and install it. Once you can run `vagrant --version` in a terminal or command prompt, continue with these instructions.

# Install vagrant-spk

Uh, so this will be a shell script, I was thinking.

How are Windows people going to execute a shell script?

Then again, should we grow up and make it a Python script (and probably limit its dependencies to the Python standard library)? If so, then we can use e.g. py2exe and make it a single EXE file that you place somewhere that's always on the %PATH%.

We could write it in Go. Hmm. Or we could write it in C++. Or we could write it in JavaScript and for Windows convenience, use JSDB: http://jsdb.org/ which allows

Turns out NSIS offers a way to modify %PATH%, if we need to go down that road:

* http://nsis.sourceforge.net/Path_Manipulation
* https://stackoverflow.com/questions/11272066/nsis-how-to-set-an-environment-variable-in-system-variable

# Create packaging template files, with vagrant-spk init

In this step, you'll create a package skeleton. In the next step, you'll customize these files.

First, make sure you are in the directory of the app you want to port. That usually means that when you list the directory, you should see an `index.php` file. For example:

```
$ ls index.*
index.php
$
```

Or, on Windows:

```
> dir index.*
index.php
>
```

If you see the following instead:

```
$ ls index.*
ls: cannot access index.*: No such file or directory
```

You probably need to use `cd` to switch into the directory containing the app you want to port.

Now, run:

```
$ vagrant-spk init
```

It will create the following files, which you will customize over the course of this guide.

* `.sandstorm/Vagrantfile` - This file contains information on how to start the virtual machine that `vagrant-spk` uses.
* `.sandstorm/sandstorm-pkgdef.capnp` - This file contains information about the package, such as its name.
* `.sandstorm/sandstorm-files.list` - This is a list of all the files from the operating system that will become part of the SPK.

If you have a `.gitignore` file, it will add this line to it:

```
.sandstorm/tmp/
```

Feel free to add all these changes into git, if you like, and commit.

# Get your app ready for the Sandstorm sandbox

Get your app ready for the Sandstorm sandbox. This will mean ensuring the app runs properly at all.

# Verify the app runs within Sandstorm & create a files list, with vagrant-spk dev

Run vagrant-spk dev to verify if the app runs within Sandstorm. If not, loop back to "Get your app ready".

# Create the SPK file, with vagrant-spk pack

Run vagrant-spk pack to create an SPK file, containing your app and all its dependencies.

# Distribute the SPK file!

Distribute your SPK file to yourself (on your own Sandstorm instance) and (optionally) add it to the Sandstorm App List.

# Add these files to version control

Optional, but recommended: Push the files created by vagrant-spk into version control.

# Back up your key

Always a good idea.