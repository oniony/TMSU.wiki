Database Search Order
=====================

There are several ways to specify the database for TMSU to use. If multiple methods are used, they are used in this order of preference:

1. Command-line option (`--database`)
2. Environment variable (`TMSU_DB`)
3. Local database file (`.tmsu/db`)
4. Default database file (`~/.tmsu/default.db`)

Command-Line Option
===================

The database to use can be specified as a command-line option:

    $ tmsu --database=~/mydb tags --all
    fish
    chips

If this database does not exist when TMSU is run then it will be created automatically.

To save specifying it each time, you can alias `tmsu`:

    $ alias tmsu='tmsu --database=~/mydb'
    $ tmsu tags --all
    fish
    chips

Environment Variable
====================

If `--database` is not present on the command-line, TMSU will look for an environment variable
called `TMSU_DB`:

    $ export TMSU_DB=~/mydb
    $ tmsu tags --all
    fish
    chips

Local Database
==============

If `--database` is not specified and `TMSU_DB` does not exist then TMSU will next look for a database named `.tmsu/db` under the current working directory or any parent directory of the current working directory.

This allows you to have a TMSU database for a particular branch of the filesystem and have it used automatically when you are working in that part of the filesystem, e.g. from a shell.

Default Database
================

If none of the above methods are used, then TMSU uses a default database at `~/.tmsu/default.db`. If this database does not exist when TMSU is first run then it will be created automatically.