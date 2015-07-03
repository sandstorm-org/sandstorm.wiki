## KeyError: 'getpwuid(): uid not found: 1000'
$HOME needs to be set in sandstorm-pkgdef.capnp

```    
const myCommand :Spk.Manifest.Command = (
  # Here we define the command used to start up your server.
  argv = ["/sandstorm-http-bridge", "8000", "--", "python", "zerobin.py"],
  environ = [
    # Note that this defines the *entire* environment seen by your app.
+     (key = "HOME", value = "/var"),
      (key = "PATH", value = "/usr/local/bin:/usr/bin:/bin")
  ]
);
```

## OSError: [Errno 30] Read-only file system: '/someapp/somedirectory'
The app directory is read only, so create a symlink from someapp/somedirectory to /var/somedirectory