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

The following characters are not allowed anywhere within a tag name:

* Whitespace
* Comma: ,
* Slash: /
* Equals: =
* Less than: <
* Greater than: >
* Parentheses: ( and )

The following names are reserved by TMSU and so are illegal:

    .  and  or  not  eq  ne  lt  gt  le  ge
    .. AND  OR  NOT  EQ  NE  LT  GT  LE  GE

Whitespace is not allowed because it is used to delimit tag names on the commandline. Comma is not supported as a delimiter but is illegal nonetheless as it may be used as a delimiter in the future.

The slash character is illegal as it clashes with the path separator character on many operating systems. Likewise '.' and '..' are illegal as these could not be used as directory names due to many operating systems using them already for the current and parent directories aliases.

Equals, greater-than and less-than are illegal as these characters are used as tag value comparison operators, likewise for the words 'eq', 'ne', 'lt', 'gt', 'le' and 'ge'. The words 'and', 'or' and 'not' are illegal as these are the logical operators. Parentheses are used within queries to override the operator precedence so are prohibited within tag names too.