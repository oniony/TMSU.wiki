Query for files and show all of the tags for each match
---

    $ tmsu files photograph country | xargs tmsu tags
    /home/fred/photos/DCSC-142.jpg: country=uk daytime good landscape photo manual-focus
    ...

Move a File
---

TMSU promises to not alter your files so it has no in-built functionality for moving files on the filesystem. However it does now ship with a script `tmsu-fs-mv` to make the process of moving a file whilst keeping the database updated easier. This script is available in the [`misc/bin`](https://github.com/oniony/TMSU/blob/master/misc/bin/) directory.

For earlier versions, or to do this manually, run the following:

    mv SRC DST && tmsu repair --manual SRC DST

Repair moved files
---

Give both the old path (or a parent) and the new path (or parent). The following
move:

    $ mv /path/to/some/file.ext /path/to/new/location/newname.ext

Can be repaired explicitly:

    $ tmsu repair /path/to/some/file.ext /path/to/new/location/newname.ext

Or more generally:

    $ tmsu repair /path/to/some path/to/new/location

Or, where there is a common parent:

    $ tmsu repair /path/to

List untagged files in the current directory
---

    $ find . -maxdepth 1 -print0 | xargs -0 -eof tmsu tags | grep ": \$"

Or, in 0.5 or later:

    $ tmsu untagged

Include untagged files in a negative query
---

In a negative query, where you are looking for files that don't have a
particular tag or tags, you may want to include untagged files:

    $ tmsu files --path /animals not hairy && tmsu untagged /animals
