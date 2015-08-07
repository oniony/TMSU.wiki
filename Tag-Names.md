Valid Tag Names
---------------

A legal tag name consists of one or more characters from the following Unicode categories:

* Letter (L*)
* Number (N*)
* Punctuation (P*)
* Symbol (S*)

Examples of valid tag names:

* banana
* 123
* 6all00n
* under_scored
* high-fun
* !@%&
* 日本語

Illegal Tag Names
-----------------

The following names are not allowed:

    .   and  or  not  eq  ne  lt  gt  le  ge
    ..  AND  OR  NOT  EQ  NE  LT  GT  LE  GE

The following characters are not allowed anywhere within a tag name:

* Whitespace
* Slash (\)
* Backslash (\)

Whitespace is not allowed because it is used to delimit tag names on the commandline.

The slash and backslash character is illegal as it clashes with the path separator character on many operating systems. Likewise '.' and '..' are illegal as these could not be used as directory names due to many operating systems using them already for the current and parent directories aliases.