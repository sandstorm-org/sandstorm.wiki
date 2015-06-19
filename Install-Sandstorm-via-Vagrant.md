Developing Sandstorm apps on a Mac (or other non-Linux platform)
====

Sandstorm only runs on Linux, which means if you've got a shiny new Macbook, you've got a couple of options for hacking on Sandstorm, or developing new apps for it.

1. Dual boot some flavor of Linux (kind of a pain to set up!)
2. Run a VM on your machine as a desktop app (slow!)
3. Run a VM on your machine using Vagrant (awesome!)

This page should help you get up and running with Vagrant.

This guide _should_ apply to Windows, too, but we have not yet tested it on Windows.

## What is Vagrant ##

[Vagrant](http://vagrantup.com/) is a way to make using a virtual machine (VM) for your dev environment as easy and pleasant as possible.

Vagrant reads a configuration file (typically `$PROJECT_ROOT/Vagrantfile`) that specifies an OS and a set of provisioning scripts that get you set up with a standard development environment for hacking on `$PROJECT`. Sandstorm, luckily, has one of these.

In addition to getting a pre-configured VM up and running, Vagrant gives you easy configuration for (1) syncing files between your Host and Guest OS (ie your mac and your linux VM) and (2) for port forwarding. What that means in practice is you mostly don't have to be aware of your VM—you can use whatever OS X text editor and browser you like for development, and Vagrant will happily pipe your files and requests through to the VM.

## Getting Started ##

Vagrant works with a bunch of different virtualization systems. VirtualBox is free, and easy to set up on your machine. So your first two steps:

1. Install [Vagrant](https://www.vagrantup.com/downloads.html) via the instructions on the Vagrant website.
2. Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) via the instructions on the Virtualbox website.

(Note: If you prefer to use Homebrew, you can try these instead: `brew install vagrant` and `brew cask install virtualbox`.)

Make sure your system has git:

```
git --version
```

This should output something like `git version x.y.z`. If so, great! Otherwise, you'll need to install git.

While that's getting set up, make sure you grab the Sandstorm source files, and cd into the Sandstorm directory.

```
git clone https://github.com/sandstorm-io/sandstorm.git
cd sandstorm
vagrant up
```

You're looking for this message:

If you get a `vagrant: Command not found` error, then make sure you've properly installed VirtualBox and Vagrant.

This will go and fetch a simple version of Ubuntu, and get it set up for Sandstorm. When you get your shell prompt back, Sandstorm should now be running.

## How to use Sandstorm ##

You should now be able to visit http://localhost:6080/ and see the Sandstorm interface. Sandstorm is now running properly on your computer, which means you can install apps, create documents with them, develop apps, and more.

Here is how to sign in as an admin, using the pre-made developer accounts:

* Visit http://localhost:6080/ in a web browser.
* Click the **Sign in** button in the top.
* Click **Sign in with a Dev Account**.
* Click **Log in as Alice (admin)**.

You should be able to enjoy the Sandstorm interface now. (If you're a developer, you might use the other accounts, such as Bob and Carol, to test how an app responds to different users visiting it.)

## What's Next ##

What's next depends on what you're trying to do.

### If your goal is to try Sandstorm as a user, not a developer ###

### If your goal is to develop an app for Sandstorm ###




You'll need to know the following:

If you're working on Sandstorm itself, you're in pretty good shape. Vagrant will mount the `sandstorm/` directory to `/vagrant/` and sync changes between the two.

If you're developing an app for Sandstorm, you might want to mount your app's directory as well.

Before you do that, you should `vagrant up` at least once so the provisioning scripts run correctly (or if you're clever, edit the Vagrantfile to move 'em to the right place.)

Make an edit to the `sandstorm/Vagrantfile` to mount your app's directory, or make a copy of sandstorm's Vagrant file with similar edits:

~~~
config.vm.synced_folder ".", "/vagrant", disabled: true   # disable the default mounting 
config.vm.synced_folder ".", "/vagrant/sandstorm"         # mount sandstorm to /vagrant/
config.vm.synced_folder "/Users/<username>/<project-dir>", "/vagrant/<project-dir>" # mount my app's directory to /vagrant
~~~

That way you can run `spk` or `meteor-spk` inside of vagrant, and have your app files sync'd with my machine for development.

## Some Hacks for Meteor ##

Meteor is awesome, but there's at least one gotcha when trying to run it in Vagrant. After installing Meteor on your Vagrant VM, with the standard meteor installer, and also setting up the `meteor-spk` tool, you might run into an issue where `mongodb` refuses to start.

There's a weird interaction between `mongodb` and Vagrant's folder sharing. A simple workaround is to mount your `/vagrant/<project-dir>/.meteor/local` folder from somewhere outside of the share. Credit goes to [this post on StackOverflow](http://stackoverflow.com/questions/25712468/cant-create-working-meteor-js-project-on-a-vagrant-box)

```
sudo mount --bind /home/vagrant/<project-dir>/.meteor/local/ /vagrant/<project-dir>/.meteor/local/
```

And you should be able to start up meteor after that!