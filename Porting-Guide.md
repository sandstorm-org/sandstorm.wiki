# Sandstorm Porting Guide

This tutorial will show you how to port an app to [Sandstorm](https://sandstorm.io) in five minutes.

## Prerequisites

* Install Linux. Kernel version 3.12 or later. [Ubuntu](http://ubuntu.com) 14.04 is sufficient.
* Install Sandstorm: `curl https://install.sandstorm.io | bash`
  * You will use this local Sandstorm server for development, so make sure it's running.
  * Be sure to choose "yes" when asked if you want to install the dev tools.

## Steps

### Write an app

You can write your app on absolutely any tech stack that runs on Linux. Just write a web app the way you normally would. Make sure it stores all data under `/var`, because the rest of the filesystem will be read-only when running in Sandstorm.

For the sake of this tutorial, we'll use this simple [Node.js](http://nodejs.org) app, which will call `main.js`:

    var http = require('http');
    http.createServer(function (req, res) {
      res.writeHead(200, {'Content-Type': 'text/plain'});
      res.end('Hello World\n');
    }).listen(10000, '127.0.0.1');
    console.log('Server running at http://127.0.0.1:10000/');

Make sure you have Node installed, so that this app runs when you type:

    node main.js

### Create a Sandstorm package definition

In your app's source directory, type:

    spk init -p 10000 -- node main.js

This tells Sandstorm that the command to start your app is `node main.js` and that it can then connect to the HTTP interface on 10000.

This command will write the file `sandstorm-pkgdef.capnp` capturing the new configuration. Feel free to open it up and see what has been written. You can adjust a lot of things here.

### Test your app in dev mode

Again in your package directory, type:

    spk dev

This command temporarily registers your app with your locally-installed Sandstorm server. If you browse to your server and look at your files menu, you'll now see that your app is available there and you can create a new instance. Do so, and make sure it works.

While in dev mode, make sure to test _all_ of the features of your app. Sandstorm is watching what your app does and is making a list of all of your app's runtime dependencies, so it can make a package out of them. If you fail to test in dev mode, it might not work in production.

When done, press `Ctrl+C` at your terminal to exit dev mode.

### Inspect the file list

The `spk` tool has created a text file called `sandstorm-files.list` listing all the files used by your app. Open it in a text editor and verify that it looks reasonable. You may in particular want to verify that it hasn't pulled in any personal files from your system, although the default configuration hides `/home`, `/etc`, and `/var` which should stop most leaks. If any files look wrong, you should remove them from the list, and then edit `sandstorm-pkgdef.capnp` to list those files as "hidden" so that they don't get re-added to the list the next time you run in dev mode. You should probably also re-run `spk dev` and test your app again.

### Build your package

Type:

    spk pack my-app.spk

This will build `my-app.spk` for distribution. You can upload this to any Sandstorm server by going to the `/install` URL.

### That's it

Pretty easy, huh?

## WTF you're just pulling files off my hard drive?!!?!?!!1

Yes. A Sandstorm package must include all of the userspace files needed to run your server, including binaries, libraries, modules, shared data files, etc. The easiest way to find out what needs to be in your package is for Sandstorm to watch your app as it runs.

That said, a serious project with multiple engineers will want something more hermetic and reproducible. By editing `sandstorm-pkgdef.capnp`, you can tell Sandstorm not to look for files on your actual host system, but rather look in some other directory that you set up yourself. So, you could create a clean "chroot" environment inside a separate directory, then tell Sandstorm to look for files there. The details of how to set up chroot environments are beyond the scope of this document, but are already widely-understood and not specific to Sandstorm; just Google it. :)