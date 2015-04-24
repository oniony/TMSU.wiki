**THIS IS A WORK IN PROGRESS**

Tagging
=======

Tag a file
----------

To tag a file simply specify the name of the file and the list of tags you want to apply to it:

    $ tmsu tag banana.jpg fruit art drawing
    tmsu: New tag: fruit
    tmsu: New tag: art
    tmsu: New tag: drawing
    $ tmsu tags banana.jpg
    art  drawing  fruit

The 'new tag' messages let you know that TMSU has automatically created the tags mentioned. This makes it easy to see where you have mistyped. (Note that it is possible to disable automatic tag creation in configuration.)

Tag multiple files
------------------

To tag multiple files, use the `--tags` option, which allows you to put the list of tags first:

    $ tmsu tag --tags "fruit art drawing" *.jpg
    $ tmsu tags *.jpg
    apple.jpg: art drawing fruit
    banana.jpg: art drawing fruit
    pomegranate.jpg: art drawing fruit

If you have a large number of files to tag with different tags then you can read the file and tag information from standard input:

    $ tmsu tag -
    pear.jpg art drawing fruit
    tree.jpg art painting
    ^D

The most common use for this feature is to read tagging information from a text file:

    $ tmsu tag - <taggings.txt

Copy tags from another file
---------------------------

To copy tags from another file use the `--from` option:

    $ tmsu tag --from=apple.jpg grapefruit.jpg
    $ tmsu tags grapefruit.jpg
    art  drawing  fruit

Tag directories
---------------

Directories can be tagged in the same way as files. By default only the directory entry itself is tagged, the files inside are not added to the database. This is often fine but should you wish to also tag the files inside then use the `--recursive` option:

    $ tmsu tag --recursive ~/art

See [Handling Directories](Handling Directories) for more information.

Create a tag
------------

By default tags are created automatically when files are tagged. However it is possible to create tags manually:

    $ tmsu tag --create small medium large

*Note: when automatic tag creation is turned off then new tags must be created in this way.*

Give a tag a value
------------------

In addition to simple named tags, TMSU also supports tags with values. These values are, by default, created automatically when first mentioned.

    $ tmsu tag artichoke.jpg year=2015 author=Sally
    tmsu: New value '2015'
    tmsu: New value 'Sally'
    $ tmsu tags artichoke.jpg
    author=Sally  year=2015

`year=2015` and `author=Sally` are not tags: the tags are `year` and `author`. The values are stored separately in the database.

Querying
========

Find files with a tag
---------------------

To find files with a particular tag use the `files` subcommand:

    $ tmsu files art
    apple.jpg  banana.jpg  cucumber.jpg

Find files with a set of tags
-----------------------------

If you specify multiple tags then only the files that have all of these tags are identified:

    $ tmsu files art salad
    cucumber.jpg

More complicated queries
------------------------

You can also use a variety of operators and parentheses for more complex queries:

    $ tmsu files art and (salad or fruit) and not yellow
    apple.jpg  cucumber.jpg

Queries can also made based on the values of tags:

    $ tmsu files year = 2015
    arctichoke.jpg
    $ tmsu files year = 2014
    avocado.jpg
    $ tmsu files "year > 2010"
    artichoke.jpg  avocado.jpg

Because my shell interprets the `>` operator as a stream redirect I had to place the query in quotes. Alternatively the character could have been escaped with a backslash or the alternative, textual operator names used:

    $ tmsu files year \> 2010
    artichoke.jpg  avocado.jpg
    $ tmsu files year gt 2010
    artichoke.jpg  avocado.jpg

Retrieve files or directories only
----------------------------------

Sometimes you may only be interested in directories or files. You can limit what items are returned using the `--file` and `--directory` options:

    $ tmsu files --file music
    01-woohoo.mp3  02-bliss.mp3
    $ tmsu files --directory music
    TheSheep-Baaah

Files by path
-------------

To limit the files retrieved to those under a particular use the `--path` option:

    $ tmsu files --path=. animals
    lion.mpg