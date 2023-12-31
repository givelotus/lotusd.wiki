If doing a release for a major network upgrade:
* [ ] Add next upgrade time and set replay protection time to new hardfork time ([see example patch](https://github.com/LogosFoundation/lotusd/pull/277)).  Hardforks should are twice yearly and done on the solstices.
* [ ] Update checkpoints if doing an upgrade release
* [ ] Update default chain param constants (src/networks/abc/chainparamsconstants.cpp). This can be done via `contrib/source-control-tools/patch-recipes/update-chainparams.sh`, but may require some manual modification for MacOS and windows.

Steps applicable to all releases, and should be done after the above steps if this is a major release:
* [ ] Update the minor or patch version of the release for bugfixes, or major version number for protocol updates.
* [ ] Post notification for people to upgrade
* [ ] Coordinate with exchange(s) to upgrade
* [ ] Publish release binaries to GitHub

Post-fork
* [ ] Patch release to add a checkpoint
