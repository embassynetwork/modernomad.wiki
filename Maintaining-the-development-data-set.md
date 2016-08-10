Keeping an up to date data set for development helps us get new developers up and running faster while giving all developers for modernomad a common set of data to work with and test against.

Its important that we keep the data updated to reflect the latest migrations and avoid conflicts between potentially incompatible data sets. Any time you make a change to the database that will be reflected in the data 

We have consolidated all of the syncdb, migrations, etc into one easy to use script.  This will setup your Postgres DB, run the migrations and boot initial data into Postgres.

```$
$ ./scripts/boostrap.sh
```

You will then automatically have one location, Treehouse, which has a few reservations and events. The superuser for the development account is

* User:  test@embassynetwork.com
* Pass:  password

######  To Make Migrations to Existing Data

1. Run `bootstrap.sh` to clear your database of any extraneous data.
1. Make changes to your database models
1. Run `./manage.py schemamigration <app_name> --auto`
1. Run `./manage.py migration <app_name>`
1. Run `./scripts/dumpdata.sh`
1. Run `./scripts/bootstrap.sh`
1. Fix any errors with the bootstrap process
1. Run a `git diff` to verify your changes are as you expect.

######  To Add Data to Initial Data

1. Run `bootstrap.sh` to clear your database of any extraneous data.
1. Make changes you want.
1. Run `scripts/dumpdata.sh` to load your database into the initial data file.
1. Run a `git diff` to verify your changes are as you expect.