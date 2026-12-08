# sa_data_files

The text data files of GTA San Andreas PC 1.0 (`data/**/*.dat`, `*.ide`, `*.ipl`), the base for fixes to them, shipped
with each release of [sa_modern](https://github.com/Almamu/sa_modern) (as [sa_scm_sources](https://github.com/Almamu/sa_scm_sources)
is for the scripts).

- **The base** is the first commit, tagged `v1.0-base`: the 217 files exactly as PC 1.0 ships them, byte for byte (CRLF
  line ends kept: `.gitattributes` turns git's text handling off). `originals.sha256` lists their sha256s, so
  `sha256sum -c originals.sha256` on the base checks them.
- **The fixes** are the commits after the base, **one fix per pull request** (pull requests are squash-merged, each one
  becomes one fix commit). Each commit says what it fixes, in which file, and where it was found. Keep the files' CRLF
  line ends and the game's own formatting.
- **Releases:** sa_modern pins this repository and puts the fixed files in each release archive under `data/`, to be
  copied over the game's own.

Only text files are here. The binary IPLs inside `models/gta3.img` and the other archives aren't.
