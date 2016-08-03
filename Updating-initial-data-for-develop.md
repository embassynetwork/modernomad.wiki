######  To Add Data to Initial Data

1. Run `bootstrap.sh` to clear your database of any extraneous data.
1. Make changes you want.
1. Run `scripts/dumpdata.sh` to load your database into the initial data file.
1. Run a `git diff` to verify your changes are as you expect.