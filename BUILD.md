Create a series of CLI utilities in C++ to synchronize browser bookmarks on a RenkuOS system.

The native WebPositive bookmarks are taken as the canonical set of bookmarks. 
All utilities either convert to or from WebPositive format.
WebPositive bookmarks are 0-byte files with the website details
contained in extended attributes
location: /boot/home/config/settings/WebPositive/Bookmarks 
There is an obsolete conversion utility for reference: https://github.com/HaikuArchives/BookmarkConverter/tree/master

The utilities listed below will all have the following parameters:
-s   --simulate-only  Make no actual changes, just show what would have been done
-n   --no-clobber     do not overwrite existing bookmarks in target format. Similarity is decided by both name and URL
-h   --help           This help text
-v   --version

Take this one phase at a time. wait for me to download, compile and test before you move on to the next test.

If a sample bookmark file would help, ask me for one.

Phase 1
Firefox bookmarks on this system are stored in /boot/home/config/settings/Mozilla/Firefox/n3a0pqfz.default-default/places.sqlite
Need a way to find the equivalent directory on other systems since part of this pathname is apparently generated randomly.
- create firefox2webpositive - this utility reads the Firefox bookmarks and creates new WebPositive bookmarks and directories, overwriting existing bookmarks with the same name
- create webpositive2firefox - this utility reads the WebPositive bookmarks and creates new Firefox bookmarks and categories, overwriting existing bookmarks with the same name

Advise whether it is worthwhile to use the same utilities for the Firefox-derivatives Floorp, Iceweasel, Iceweasel_esr, Librewolf and Waterfox, with auto-recognition of installed browsers
or whether we should rather build separate XXX2webpositive and webpositive2XXX utilities for each.

Phase 2
The Falkon browser stores its bookmarks in /boot/home/config/settings/falkon/profiles/default/bookmarks.json 
- create falkon2webpositive - this utility reads the Falkon bookmarks and creates new WebPositive bookmarks and directories, overwriting existing bookmarks with the same name
- create webpositive2falkon - this utility reads the WebPositive bookmarks and creates new Falkon bookmarks and categories, overwriting existing bookmarks with the same name

Phase 3
The Otter browser stores its bookmarks in /boot/home/config/settings/Otter/otter/bookmarks.xbel
- create otter2webpositive - this utility reads the Otter bookmarks and creates new WebPositive bookmarks and directories, overwriting existing bookmarks with the same name
- create webpositive2otter - this utility reads the WebPositive bookmarks and creates new Otter bookmarks and categories, overwriting existing bookmarks with the same name

Phase 4
The Envoi browser (https://github.com/idumych/envoi) on this system stores its bookmarks in /boot/home/config/settings/Envoi/014r5nrg.default/places.sqlite-wal
Need a way to find the equivalent directory on other systems since part of this pathname is apparently generated randomly.
- create envoi2webpositive - this utility reads the Envoi bookmarks and creates new WebPositive bookmarks and directories, overwriting existing bookmarks with the same name
- create webpositive2envoi - this utility reads the WebPositive bookmarks and creates new Envoi bookmarks and categories, overwriting existing bookmarks with the same name

Phase 5
The Basilisk browser (https://repo.palemoon.org/Basilisk-Dev/Basilisk) on this sytem stores its bookmarks in /boot/home/config/settings/Basilisk/gcbj7vnt.default/places.sqlite-wal
Need a way to find the equivalent directory on other systems since part of this pathname is apparently generated randomly.
- create basilisk2webpositive - this utility reads the Basilisk bookmarks and creates new WebPositive bookmarks and directories, overwriting existing bookmarks with the same name
- create webpositive2basilisk - this utility reads the WebPositive bookmarks and creates new Basilisk bookmarks and categories, overwriting existing bookmarks with the same name

Phase 6
The RChromium browser stores its bok marks in /boot/home/config/settings/RChromium/bookmarks
- create rchromium2webpositive - this utility reads the RChromium bookmarks and creates new WebPositive bookmarks and directories, overwriting existing bookmarks with the same name
- create webpositive2rchromium - this utility reads the WebPositive bookmarks and creates new RChromium bookmarks and categories, overwriting existing bookmarks with the same name
