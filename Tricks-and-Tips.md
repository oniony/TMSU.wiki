Tagging
===

Copy tags from another file
---

To copy tag our picture `artichoke.jpg` with the same tags as `avocado.jpg`:

    $ tmsu tag --from=avocado.jpg artichoke.jpg

Querying
===

Query for files and show all of the tags for each match
---

    $ tmsu files photograph country | xargs tmsu tags
    /home/fred/photos/DCSC-142.jpg: country=uk daytime good landscape photo manual-focus
    ...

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

Filesystem Operations
===

TMSU does not make any changes to your files in the filesystem (other than to its own dataabase). As such, TMSU does not include any functionality for moving or renaming files. To make these operations easier, TMSU now includes a set of scripts for performing these operations:

Delete a file
---

    $ tmsu-fs-rm path/to/file

Alternatively this can be done manually:

    $ rm path/to/file && tmsu untag --all path/to/file

Move or rename a file
---

    $ tmsu-fs-mv path/to/file new/path

Or manually:

    $ mv path/to/file new/path && tmsu repair --manual path/to/file new/path

Merge files
---

Sometimes you may wish to remove duplicates of a file, e.g. as identified by `tmsu dupes`. To combine multiple files into one, preserving all of the taggings:

    $ tmsu-fs-merge path/to/file1 path/to/keep

This will delete all but the last file specified, applying the tags from each file deleted to the final file.

To do this manually:

    $ tmsu tag --from=path/to/file1 path/to/keep && rm /path/to/file1 && tmsu untag --all /path/to/file1

Repairing
===

Repair moved files
---

It is possible to repair files that have been already moved on disk. TMSU stores the fingerprint (cryptographic hash) of the tagged files in the database so that it can identify where files have been moved to (providing they have not been altered).

The following move:

    $ mv /path/to/some/file.ext /path/to/new/location/newname.ext

Can be repaired explicitly:

    $ tmsu repair --manual /path/to/some/file.ext /path/to/new/location/newname.ext

Or more generally, specifying a path to search for matching files:

    $ tmsu repair /path/to/new
