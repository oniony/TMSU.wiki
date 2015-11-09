Valid Tag Names
---------------

As of TMSU v0.6.0, the restrictions on tag and value names have been relaxed. The following are the current rule: please see the page history for restrictions applicable to earlier versions.

A legal tag name consists of one or more characters from the following Unicode categories:

* Letter (L*)
* Number (N*)
* Punctuation (P*)
* Symbol (S*)
* Space ()

Examples of valid tag names:

* banana
* 123
* 6all00n
* under_scored
* high-fun
* !@%&
* 日本語
* in space

Illegal Tag Names
-----------------

The following names are not allowed:

    .   and  or  not  eq  ne  lt  gt  le  ge
    ..  AND  OR  NOT  EQ  NE  LT  GT  LE  GE

The following characters are not allowed anywhere within a tag name:

* Slash (\)
* Backslash (\)

The slash and backslash character is illegal as it clashes with the path separator character on many operating systems. Likewise '.' and '..' are illegal as these could not be used as directory names due to many operating systems using them already for the current and parent directories aliases.

Escaping Problematic Characters
-------------------------------

Some characters, such as the comparison operators or space characters, need to be escaped if they are to be used within a tag name. To escape a character precede it with a backslash. (You may also need to additionally using quotes to hide the escaping from your shell.)

    tmsu tag somefile 'a\=b'