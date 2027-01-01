# Noctalia plugins for StarlitOS

Plugins for [Noctalia](https://noctalia.dev) that StarlitOS ships with changes of its own.
This is meant to be temporary: a plugin leaves here once its own repository has everything
we need.

| Plugin | From | What is different here |
| --- | --- | --- |
| [`mx-control`](mx-control) | [gamaraan/noctalia-mxcontrol](https://github.com/gamaraan/noctalia-mxcontrol) | Version 0.2.6 from [community-plugins](https://github.com/noctalia-dev/community-plugins/tree/main/mx-control), which its own repository does not have yet, fixes from its open pull requests [#8](https://github.com/gamaraan/noctalia-mxcontrol/pull/8) and [#10](https://github.com/gamaraan/noctalia-mxcontrol/pull/10), and it works with Solaar's Flatpak |

## Use it

Add this repository to Noctalia as a source:

```sh
noctalia msg plugins source add starlit git https://github.com/starlit-os/noctalia-plugins
noctalia msg plugins enable gamaraan/mx-control
```

The plugins keep their original ids. If two sources have the same plugin, Noctalia uses the
one from the source listed last.

## Work on it

Each plugin is a directory that has its own repository's history merged into it. To take new
changes from there:

```sh
git fetch https://github.com/gamaraan/noctalia-mxcontrol main
git merge -X subtree=mx-control FETCH_HEAD
```

Then run `tools/catalog`, which writes `catalog.toml` from each `plugin.toml`. Noctalia reads
that file to find the plugins.

Every plugin has its own licence, in its directory.
