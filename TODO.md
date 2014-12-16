In Progress
-----------

This is the task that I am currently working on.

* Issue #6: read actions for tag/untag commands (maybe others) from standard input.

High
----

This is the stuff I hope to work on next. Tasks will get swapped around with In Progress depending upon how much time I have and what mood I'm in.

* Split out API so TMSU can be embedded in other programs.
    - This could be the storage layer or maybe a layer above.
    - A lot of logic from the cli layer needs to be moved down to API.
* Issue #8: search for .tmsu directory in and above working directory for database
* Issue #7: parser stack overflow: detect and report
* Windows support
    - Evaluate Dokan for Windows support.
    - Ensure 'repair' file move detection works (as it uses / for root).
* Testing
    - Improve unit-test coverage, especially on 'files' subcommand.
    - Add benchmarks

Medium
------

These tasks I hope to work on soon.

* Use Markdown instead of homegrown markup
* Sort values (at least) numerically.
* Issue #5: meta-tags (make the values the tags)
* Go Lint
    - On GitHub
* Code generation
    - http://clipperhouse.github.io/gen/
* Escape whitespace with ls style -b option.
* Subcommand aliases and unambiguous shortening.
* Option on 'tags -a' for listing tags that have values.
    - should it do this by default?
* Consider switching from Hanwen to bazil.org.
* Replace tag implication functionality with tag relationships.
    - Implication: A ⇒ B        (A => B)
    - Equilavence: A ⇔ B        (A <=> B)
    - Exclusion: A ⇒ ¬B         (A </> B)
* Improve Zsh query completion.
    - Suggestion for tags and operators should be contextual.
* Add recursive option to 'tags' subcommand.
* Basic auto-tags - provide information already store as auto-tags:
    - File size auto:size
    - File/dir auto:type
    - Modificaiton date auto:mod-date
* Man page generation.
  - Sub-command description and options.

Low
---

These tasks I hope to do one day but are not currently a priority.

* Support for whitespace in tag names/values
    - Investigate supporting spaces in tag values.
    - Handle apostrophes in queries, i.e. quoted strings.
    - Issue #69: Add comma as tag delimiter in --tags form of subcommands.
* Expanded auto-tags phase 2
    - MIME type
    - Image dimensions
    - video length
    - EXIF information 
* Additional VFS operations.
    - Tagging file in VFS should add tags to existing entry rather than create
    new one.
    - Copying symbolic link from one tag directory to another should add that tag.
* Way to pull tags to parent directory up or push them down to child files.
* Storage level operations should ensure database consistency. E.g. deleting a tag should result in corresponding taggings being deleted.
