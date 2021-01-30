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
git reset --hard <good commit> (ee83893 from `git log --oneline`)) will reset all tracked files from your working copy.

git clean -df will clean your working directory from files that are not tracked. -d will delete directories that are not tracked.