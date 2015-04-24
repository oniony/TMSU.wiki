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

To tag files with the same set of tags as other files use the `--from` option:

    $ tmsu tag --from=apple.jpg grapefruit.jpg
    $ tmsu tags grapefruit.jpg
    art  drawing  fruit

Occasionally you may wish to create a tag without actually applying that tag to any files:

    $ tmsu tag --create small medium large

This is especially useful if automatic tag creation is disabled as this is then the only way to create a new tag.