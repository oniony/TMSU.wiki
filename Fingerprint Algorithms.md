What's a Fingerprint?
---------------------

When you tag a file, TMSU will create a *fingerprint* of the file and store that in the database. Just as a person's fingerprint can uniquely identify them within the global population, a file fingerprint can uniquely identify a file from all the files in the world. The chance of two different files generating the same fingerprint is statistically extremely unlikely.

Use In TMSU
-----------

TMSU uses the saved file fingerprints for two purposes:

  * Database repairs
  * Duplicate file identification

TMSU can find the new path of moved and rename files by finding the new path with the same fingerprint. Duplicate files can be identified within the database as having the same fingerprint and therefore contents.

Algorithms
----------

By default, TMSU uses a modified version of the SHA256 algorithm called 'dynamic:SHA256'. This algorithm was selected as it will provide excellent security and *adequate* performance for a wide range of uses.

Several different algorithms are supported:

  * SHA256
  * MD5
  * SHA1
  * dynamic:SHA256
  * dynamic:MD5
  * dynamic:SHA1
  * symlinkTargetName
  * symlinkTargetNameNoExt

Use the following as a guide to which algorithm you should use:

  * For optimum performance on a local disk choose MD5.
  * For optimum performance on a remote filesystem choose dynamic:MD5.
  * For increased security and compatibility with other tooling choose SHA256.

Changing Algorithm
------------------

Before changing the algorithm, ensure you run a 'tmsu repair' to fix any file modifications and moves as otherwise it will not be possible to make these repairs once a new algorithm is in operation.

The algorithm TMSU uses is configured via the 'setting' table in the database, so it is set on a per database basis. 

At this time TMSU does not provide any facility for editing the settings so it is necessary to use the Sqlite3 tooling. For example, to switch to the MD5 algorithm:

    $ sqlite3 ~/.tmsu/default.db
    SQLite version 3.8.0.2 2013-09-03 17:11:13
    Enter ".help" for instructions
    Enter SQL statements terminated with a ";"
    sqlite> INSERT OR REPLACE INTO setting (name, value) VALUES ('fingerprintAlgorithm', 'MD5');
    sqlite> .q

Note that changing the fingerprint algorithm will mean any fingerprints already in the database will then be invalid. Currently fixing this is a little more complicated than it needs to be: this will be subsequently addressed with an option on the 'repair' command. To update the fingerprints to the new algorithm:

    $ sqlite3 ~/.tmsu/default.db
    SQLite version 3.8.0.2 2013-09-03 17:11:13
    Enter ".help" for instructions
    Enter SQL statements terminated with a ";"
    sqlite> UPDATE file SET size = -1;
    sqlite> .q
    $ tmsu repair

TMSU will notice that the file sizes on disk are not the -1 we updated the database with and so will recalculate them using the new algorithm.

Algorithm Details
-----------------

SHA1, SHA256 and MD5 are well known cryptographic hash functions, all of which are adequate for uniquely identifying tagged files. MD5 is known to be compromised and SHA1 is theoretically compromised but for tagging purposes this is unlikely to pose a problem.

The dynamic versions of the above algorithms behave differently for files larger than 5MB. Instead of calculating a fingerprint for the whole file's contents, instead they create a fingerprint for three 512kB portions of the file at its beginning, middle and end. This dramatically improves performance on slow filesystems, such as remote filesystems, but at the risk of not detecting all file modifications.

'symlinkTargetName' and 'symlinkTargetNameNoExt' do not actually calculate a fingerprint at all but, instead, use the tagged file's name: in the case of symbolic links the link target's name is used. These pseudo algorithms are useful for when the tagged files' names already contain a fingerprint. They were added for compatibility with Git Annex but may have wider uses:

  * 'symlinkTargetName' should be used when using Git Annex with a vanilla hash function, such as SHA256.
  * 'symlinkTargetNameNoExt' should be used when using Git Annex with a hash function that suffixes the file extension, such as SHA256E.