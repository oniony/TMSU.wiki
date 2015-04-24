Creating Tags
=============

By default tags are created automatically when files are tagged. However it is possible to create tags manually:

    $ tmsu tag --create small medium large

When automatic tag creation is turned off then new tags must be created in this way.

Tagging Files
=============

To tag a file simply specify the name of the file and the list of tags you want to apply to it:

    $ tmsu tag banana.jpg fruit art drawing
    tmsu: New tag: fruit
    tmsu: New tag: art
    tmsu: New tag: drawing
    $ tmsu tags banana.jpg
    art  drawing  fruit

The 'new tag' messages let you know that TMSU has automatically created the tags mentioned. This makes it easy to see where you have mistyped. (Note that it is possible to disable automatic tag creation in configuration.)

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

To copy tags from another file use the `--from` option:

    $ tmsu tag --from=apple.jpg grapefruit.jpg
    $ tmsu tags grapefruit.jpg
    art  drawing  fruit

Tagging Directories
===================

Directories can be tagged in the same way as files. By default only the directory entry itself is tagged, the files inside are not added to the database. This is often fine but should you wish to also tag the files inside then use the `--recursive` option:

    $ tmsu tag --recursive ~/art

See [Handling Directories](Handling Directories) for more information.