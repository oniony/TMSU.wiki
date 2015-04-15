Query for files and show all of the tags for each match
---

    $ tmsu files photograph country | xargs tmsu tags
    /home/fred/photos/DCSC-142.jpg: country=uk daytime good landscape photo manual-focus
    ...

Move a file
---

TMSU promises to not alter your files so it has no in-built functionality for moving files on the filesystem. However it does now ship with a script `tmsu-fs-mv` to make the process of moving a file whilst keeping the database updated easier. This script is available in the [`misc/bin`](https://github.com/oniony/TMSU/blob/master/misc/bin/) directory.

For earlier versions, or to do this manually, run the following:

    mv SRC DST && tmsu repair --manual SRC DST

Repair moved files
---

It's possible to repair files that have been already moved on disk. TMSU stores the fingerprint (cryptographic hash) of the files so that it can identify where files have been moved to, providing they have not been altered.

The following move:

    $ mv /path/to/some/file.ext /path/to/new/location/newname.ext

Can be repaired explicitly:

    $ tmsu repair --manual /path/to/some/file.ext /path/to/new/location/newname.ext

Or more generally:

    $ tmsu repair /path/to/new

List untagged files in the current directory
---

    $ tmsu untagged

In earlier versions this can be achieved with the following command:

    $ find . -maxdepth 1 -print0 | xargs -0 -eof tmsu tags | grep ": \$"

Include untagged files in a negative query
---

In a negative query, where you are looking for files that don't have a
particular tag or tags, you may want to include untagged files:

    $ tmsu files --path /animals not hairy && tmsu untagged /animals