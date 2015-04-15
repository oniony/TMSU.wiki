Query for files and show all of the tags for each match
---

    $ tmsu files photograph country | xargs tmsu tags
    /home/fred/photos/DCSC-142.jpg: country=uk daytime good landscape photo manual-focus
    ...

Remove a file
---

TMSU now ships with a script to both remove the file on the filesystem and update the database:

    $ tmsu-fs-rm path/to/file

Alternatively this can be done manually:

    $ rm path/to/file && tmsu untag --all path/to/file

Move a file
---

TMSU now ships with a script to move the file on the filesystem(s) and update the database:

    $ tmsu-fs-mv path/to/file new/path

Alternatively this can be done manually:

    $ mv path/to/file new/path && tmsu repair --manual path/to/file new/path

Merge files
---

TMSU now ships with a script to make dealing with duplicate files easier. To combine multiple files into one, preserving all of the taggings:

    $ tmsu-fs-merge path/to/file1 path/to/keep

This will delete all but the last file specified, applying the tags from each file deleted to the final file.

To do this manually:

    $ tmsu tag --from=path/to/file1 path/to/keep && rm /path/to/file1 && tmsu untag --all /path/to/file1

Repair moved files
---

It's possible to repair files that have been already moved on disk. TMSU stores the fingerprint (cryptographic hash) of the tagged files in the database so that it can identify where files have been moved to (providing they have not been altered).

The following move:

    $ mv /path/to/some/file.ext /path/to/new/location/newname.ext

Can be repaired explicitly:

    $ tmsu repair --manual /path/to/some/file.ext /path/to/new/location/newname.ext

Or more generally, specifying a path to search for matching files:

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