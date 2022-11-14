Pre-hardfork
- [ ] Add next upgrade time and set replay protection time to new hardfork time ([see example patch](https://github.com/LogosFoundation/lotusd/pull/277))
- [ ] Update default assume valid to the previous hardfork (src/networks/abc/chainparamsconstants.cpp). This can be done via `contrib/source-control-tools/patch-recipes/update-chainparams.sh`, but may require some manual modification for MacOS and windows.
- [ ] Update checkpoints if doing an upgrade release
- [ ] Update version number and do a release
- [ ] Setup a fork testnet

Post-fork
- [ ] Point release to add a checkpoint
