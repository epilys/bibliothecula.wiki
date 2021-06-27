Welcome to the bibliothecula wiki!

https://www.nayuki.io/page/designing-better-file-organization-around-tags-not-hierarchies

## Export formats

Zotero's formats:
https://github.com/aurimasv/zotero-import-export-formats

https://en.wikipedia.org/wiki/Microformat

https://en.wikipedia.org/wiki/JSON-LD

## `sqlite` extensions

### data integrity

Hashes:

- https://www.sqlite.org/src/file?name=ext/misc/shathree.c&ci=tip

Checksums:

- https://www.sqlite.org/src/file?name=ext/misc/cksumvfs.c&ci=tip

## Open design questions

- Should Binary and Text metadata be the same table? Currently they are not, because I found it impossible to use with django.
- Should Documents also be metadata? That way you can have tags on tags, files attached to tags, and so on.
- How should the FUSE interface be?