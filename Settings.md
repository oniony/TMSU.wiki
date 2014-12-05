Settings
========

Each TMSU database (since version 0.4.0) carries a `setting` table in which
per-database settings can be entered.

Making Changes
==============

To change a setting you will need to use the Sqlite3 tooling as TMSU currently
provides no way to modify these settings itself.

For example, in the following example we turn off automatic tag creation:

    $ sqlite3 ~/.tmsu/default.db
    ...
    sqlite> insert or replace into setting values ('autoCreateTags', 'no');
    sqlite> select * from setting;
    name|value
    autoCreateTags|no
    sqlite> .q

List of Settings
================

Fingerprint Algorithm
---------------------

`fingerprintAlgorithm`: the fingerprint algorithm TMSU uses to identify files by their contents.
See [Fingerprint Algorithms](Fingerprint Algorithms).

Permitted values:

  * `SHA256`
  * `MD5`
  * `SHA1`
  * `dynamic:SHA256` (default)
  * `dynamic:MD5`
  * `dynamic:SHA1`
  * `symlinkTargetName`
  * `symlinkTargetNameNoExt`

Automatic Tag Creation
----------------------

`autoCreateTags`: whether TMSU will automatically create a tag if a file is tagged with a new tag name.

Permitted values:

  * `yes` (default)
  * `no`

When set to `no`, new tags must be created manually using `tmsu tag --create tagname`.

Automatic Tag Value Creation
----------------------------

`autoCreateValues`: whether TMSU will autotmatically create a tag value if a file is tagged with a new tag value.

Permitted values:

  * `yes` (default)
  * `no`

When set to `no` it is not possible to create new tag values.