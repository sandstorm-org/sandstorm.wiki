This page documents how we at Sandstorm give credit and otherwise comply with the licenses of other open source projects when using them with the Sandstorm open source project.

- If you are adding a new third-party code copy into the Sandstorm git repository, aka "vendoring something in," add it to [LICENSE file](https://github.com/sandstorm-io/sandstorm/blob/master/LICENSE). The purpose of this file is similar to the [Debian copyright format](https://www.debian.org/doc/packaging-manuals/copyright-format/1.0/) though ours is not machine-readable yet.

- If you are adding a new third-party dependency, either via a dependency declaration **or** by vendoring something in, add it to the the [About Sandstorm](https://oasis.sandstorm.io/about) page by modifying [this template](https://github.com/sandstorm-io/sandstorm/blob/master/shell/client/shell.html).

- Make sure the license is compatible with Sandstorm's, which is Apache License 2.0.

If you have questions, ask [sandstorm-dev](https://groups.google.com/forum/#!forum/sandstorm-dev)!