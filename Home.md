Overview
========

TMSU is an application that allows you to organise your files by associating them with tags.
It provides a tool for managing these tags and a virtual file system to allow tag based access to your files.

Rather than forcing its own file browser or media player on you, TMSU provides a virtual file system that can be used with virtually any other application without modification.

TMSU's virtual file system does not store your files: it merely provides an alternative, tagged based view of your files stored elsewhere in the file system. That way you have the freedom to choose the most suitable file system for storage whilst still benefiting from tag based access.

If you are going to put time and effort into carefully cataloging your files then you want to know that this effort is not going to be tied up in some proprietary format. TMSU uses an underlying [SQLite](http://www.sqlite.org/) database which can be accessed directly using the SQLite tooling.

Tours
=====

* The [Quick Tour](http://tmsu.org/) gives you an overview of TMSU usage.
* The [Long Tour](Long Tour) is a work-in-progress but will ultimately cover all of TMSU's functionality.

Documentation
=============

TMSU has built-in help: use the `help` command.

    $ tmsu help

You can also get help on a particular subcommand:

    $ tmsu help tags

See also:

* [Frequently Asked Questions](FAQ)
* [Troubleshooting](Troubleshooting)
* [Tricks and Tips](Tricks and Tips)

Concepts
--------

* [Virtual Filesystem](Virtual Filesystem): how to mount and use the virtual filesystem.
* [Handling Directories](Handling Directories): options for tagging directories and their contents.
* [Repairing the Database](Repairing): repairing the database after files are added, modified, moved and deleted.
* [Switching Databases](Switching Databases): working with multiple TMSU databases.
* [Fingerprint Algorithms](Fingerprint Algorithms): changing the fingerprint algorithm.
* [Settings](Settings): configuring TMSU's behaviour.

Technical Details
-----------------

* [Database Schema](Database Schema): the TMSU Sqlite3 database schema.
* [Tag Names](Tag Names): supported and illegal names.
* [Tag Values](Tag Values): supported and illegal values.

Development
===========

TMSU is in active development. To see what is being worked on and how tasks have been prioritised see the [TODO list](TODO).