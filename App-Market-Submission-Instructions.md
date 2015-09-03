These are temporary instructions for submitting apps to [Sandstorm's new app market](https://apps.sandstorm.io). 

### 1. Sign up for Keybase

We use PGP and Keybase to verify app authors. Keybase has extensive documentation on how to set up GPG and create your key. See:

https://keybase.io

If you need an invite, ask Kenton or Jade.

Be sure in particular to link your Github and Twitter accounts to your Keybase profile, as they will be displayed in your app listing.

Optionally, you can skip signing up for Keybase. However, your app listing will not be linked to your identity, and people will not have proof that it came from you.

### 2. Update your app manifest to contain listing metadata

You must extend your package to contain the necessary metadata for the app market.

[Here is an example commit updating Etherpad.](https://github.com/kentonv/etherpad-lite/commit/e943f32f72bd337c59c04e83e62d37fd574805c3)

Documentation:

* [Metadata fields](https://github.com/sandstorm-io/sandstorm/blob/master/src/sandstorm/package.capnp#L216)
* [Open Source licenses](https://github.com/sandstorm-io/sandstorm/blob/master/src/sandstorm/package.capnp#L467)
* [Categories/genres](https://github.com/sandstorm-io/sandstorm/blob/master/src/sandstorm/package.capnp#L542)

**Update:** New submissions require `shortDescription` to be filled in, even though the Etherpad example did not include it. The `shortDescription` is displayed immediately under each app title in the tile view (front page).

### 3. Submit your app

Once you've built an SPK, submit it like so:

    spk publish mypackage.spk

or, if you are using vagrant-spk:

    vagrant-spk publish mypackage.spk

It will then go into the queue for us to review. We'll check that everything looks right. If it does, we'll publish the app, otherwise we'll email you to let you know what needs fixing.
