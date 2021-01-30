Updating repository steps:
```bash
$ git fetch --all
$ git tag
$ git describe --tags
$ git checkout tags/1.15.1
$ cabal clean
$ cabal update
$ cabal build all
```
```
mkdir -p ~/.cabal/bin/
cp -p dist-newstyle/build/x86_64-linux/ghc-8.10.2/cardano-cli-1.25.1/x/cardano-cli/build/cardano-cli/cardano-cli ~/.cabal/bin/
cp -p dist-newstyle/build/x86_64-linux/ghc-8.10.2/cardano-node-1.25.1/x/cardano-node/build/cardano-node/cardano-node ~/.cabal/bin/
```
git reset --hard <good commit> (ee83893 from `git log --oneline`)) will reset all tracked files from your working copy.
git clean -df will clean your working directory from files that are not tracked. -d will delete directories that are not tracked.