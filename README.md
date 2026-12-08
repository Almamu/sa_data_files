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

Only text files are here: the binary IPLs inside `models/gta3.img`, the archives, the `.gxt` texts and the other binary
files aren't.
