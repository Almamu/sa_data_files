# sa_data_files

Every text file of GTA San Andreas PC 1.0's data (the `.dat`, `.ide` and `.ipl` files, `handling.cfg`, the zones, the decision makers, `effects.fxp`, `stream.ini`...), the base for fixes to them, shipped
with each release of [sa_modern](https://github.com/Almamu/sa_modern) (as [sa_scm_sources](https://github.com/Almamu/sa_scm_sources)
is for the scripts).

- **The base** is tagged `pc-1.0` (the first commit, `v1.0-base`, had only the .dat/.ide/.ipl files; the second added the
  other text files): the 269 files exactly as PC 1.0 ships them, byte for byte (CRLF
  line ends kept: `.gitattributes` turns git's text handling off). `originals.sha256` lists their sha256s, so
  `sha256sum -c originals.sha256` on the base checks them.
- **The fixes** are the commits after the base, **one fix per pull request** (pull requests are squash-merged, each one
  becomes one fix commit). Each commit says what it fixes, in which file, and where it was found. Keep the files' CRLF
  line ends and the game's own formatting.
- **Releases:** sa_modern pins this repository and puts the fixed files in each release archive under `data/`, to be
  copied over the game's own.

- **The game's texts** (`text/american.gxt`, `text/spanish.gxt`) are here as sources, under `text/<language>/`: one
  file per GXT table (`MAIN.txt` and the mission tables, `AMBULAE.txt`...), UTF-8, one text a line in the file's order,
  `0x<key hash> <key name> = <text>`. The key names are the ones the game's code, the scripts and the data files use
  (about 72% of the keys; the others show only their hash). Accented letters are written as themselves (á, ñ, ¿...) and
  map to the GXT font's codes; the game's own Spanish texts write ¡ as `^`, as its font draws it. The `.gxt` files are
  built from these sources by [sa_modern](https://github.com/Almamu/sa_modern)'s `tools/gxt.py` (`gxt.py build text
  OUT`), which every release does. Built from the base sources, they are PC 1.0's files byte for byte:
  `text/originals.sha256` lists their sha256s (sa_modern's CI checks it). A new text is a new line with just its key
  name (`GOODBOY = ...`); the tool works out the hash.
  The texts' base is the commit tagged `pc-1.0-text`, which added these sources after the first data fixes (`pc-1.0`
  hasn't them); text fixes and new texts are commits after it, one per pull request like the others.
- **Languages:** PC has five (american, french, german, italian, spanish). The US release has only american.gxt and
  spanish.gxt, so only those have base sources; a text added for the others waits in `text/<language>/additions.txt`
  until their base exists, and only languages with a `MAIN.txt` are built.

Only text files are here: the binary IPLs inside `models/gta3.img`, the archives and the other binary files aren't.
