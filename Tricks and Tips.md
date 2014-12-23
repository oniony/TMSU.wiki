Query for files and show all of the tags for each match
---

    $ tmsu files photograph country = switzerland | xargs tmsu tags
    /home/fred/photos/DCSC-142.jpg: country=uk daytime good landscape photo manual-focus
    ...

Move a File
---

To move a file on disk and ensure it gets update in the TMSU database you can create a script:

    mv $1 $2 && tmsu repair --manual $1 $2

(The reason this currently does not exist a command in TMSU is that TMSU currently does not modify your files on disk. If you think 'mv' should be a TMSU command then please a comment on [issue #11](https://github.com/oniony/TMSU/issues/11).
 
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
