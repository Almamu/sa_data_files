# sa_data_files

The fixes to GTA San Andreas PC 1.0's text data files (the `.dat`, `.ide` and `.ipl` files, `handling.cfg`, the zones,
the decision makers, `effects.fxp`, `stream.ini`...) and to its texts, shipped with each release of
[sa_modern](https://github.com/Almamu/sa_modern) (as [sa_scm_sources](https://github.com/Almamu/sa_scm_sources) is for
the scripts).

**Only the files a fix or a feature changes are here** (sa_modern#5955). Each of them is whole, the 1.0 file with the
change, and the releases ship it whole: the data files in the resource packs below, which the game reads in place of
the player's own copy, the texts and sa_modern's own files over the player's. Every other file comes from the
player's own game, which the game reads as it is.

- **The base** is in the history, tagged `pc-1.0` (the first commit, `v1.0-base`, had only the .dat/.ide/.ipl files; the
  second added the other text files): the 269 files exactly as PC 1.0 ships them, byte for byte (CRLF line ends kept:
  `.gitattributes` turns git's text handling off). `originals.sha256` lists their sha256s: `git checkout pc-1.0 &&
  sha256sum -c originals.sha256` checks them. The files nothing changed were removed from the tree after the base
  (sa_modern#5955); `git show pc-1.0:<path>` gives any of them.
- **The fixes** are the commits after the base, **one fix per pull request**, each saying what it fixes, in which file,
  and where it was found. Keep the files' CRLF line ends and the game's own formatting.
  - A fix to a file that is in the tree is one commit (squash-merged).
  - **A fix to a file that isn't in the tree yet is "base, then fix":** the pull request's first commit adds the 1.0 file
    as it is, at its place in its pack (`git show pc-1.0:data/<path> > "resourcepacks/<pack>/data/<path>"`, subject
    `base: <path> from pc-1.0`), the second makes the fix, so
    that the second's diff is the fix. These pull requests are rebase-merged, keeping both commits. sa_modern's CI holds
    every file in the tree to differ from its 1.0 file, and its `data-files.py --diff` shows each against it.
- **The resource packs**: the fixed files are laid out as [gtasamf](https://github.com/Almamu/gtasa-multiplatform-modding)
  resource packs, ready to drag and drop, under `resourcepacks/`:
  - `resourcepacks/sa_modern fixes/`: the fixes that hold for any map (`data/timecyc.dat`, `data/object.dat`,
    `data/peds.ide`);
  - `resourcepacks/sa_modern map fixes/`: the fixes of PC's map (its `.ide` and `.ipl` files, the binary IPLs, models
    and textures of `models/gta3.img`, `gta_int.img` and `cutscene.img`). Its `pack.ini` says `requires = pc-map`, so
    sa_modern refuses it while the PS2 disc's map is in use.

  Inside a pack each file sits at its path in the game's folder (`data/maps/interior/gen_int5.ide`), and an archive's
  entry under a folder named like its archive (`models/gta3.img/countn2_stream1.ipl`), as gtasamf matches files by
  name. A text data file one pack has replaces the game's whole; the same file in several packs (a player's mod too)
  is merged as gtasamf's data-file rules say. The players' switch in gtasamf's Mods window turns a pack off.
- **Archive entries** (binary IPLs, `.dff`, `.txd`, `.col`) are stored as the archive has them, whole (a whole number
  of 2048-byte sectors). Their base is the player's own archive, which isn't here: `archives.sha256` lists the sha256
  of every entry of PC 1.0's `gta3.img`, `gta_int.img` and `cutscene.img`. Each one is "base, then fix": its
  "base: " commit adds the entry as it is, whose sha256 has to be the listed one, and the next commit makes the fix.
  sa_modern's `tools/binipl.py` shows a binary IPL as text: with `git config diff.binipl.textconv "python3
  <sa_modern>/tools/binipl.py dump"` (`.gitattributes` names the driver for `*.ipl`), `git diff` and `git log -p`
  show its records; with `git config diff.rwassets.textconv "python3 <sa_modern>/tools/rwassets.py dump"`, a `.txd`'s
  textures (name, format, size, the sha1 of the data) and a `.dff`'s materials' texture names.
- **Releases:** sa_modern pins this repository and puts `resourcepacks/` in each release archive as it is here, so
  unpacking the release into the game's folder installs the packs (gtasamf reads `<game folder>/resourcepacks/`),
  and so does copying the folder there by hand. `data/prelit_buildings.dat`, sa_modern's own file, the texts
  and the `ps2/` set are copied into the game's folder as before.
- **The game's texts** (`text/american.gxt`, `french.gxt`, `german.gxt`, `italian.gxt`, `spanish.gxt`) are kept as
  sources, under `text/<language>/`: one file per GXT table (`MAIN.txt` and the mission tables, `AMBULAE.txt`...),
  UTF-8, one text a line in the file's order, `0x<key hash> <key name> = <text>`. The key names are the ones the game's
  code, the scripts and the data files use (about 72% of the keys; the others show only their hash). Accented letters
  are written as themselves (á, ñ, ¿...) and map to the GXT font's codes; the game's own Spanish texts write ¡ as `^`,
  as its font draws it, and its French texts write the space before `!`, `?` and `:` as `_`. A new text is a new line
  with just its key name (`GOODBOY = ...`); the tool works out the hash.
  - **The texts' bases:** the commit tagged `pc-1.0-text` added american and spanish (after the first data fixes;
    `pc-1.0` hasn't them), and the one tagged `pc-1.0-text-eu` added french, german and italian, from the European PC
    1.0 release. Built from them, the sources are PC 1.0's files byte for byte: `text/originals.sha256` lists their
    sha256s (sa_modern's CI checks it).
  - **Only the tables a fix or a new text changes are in the tree** (today each language's `MAIN.txt`), whole. A table
    with no changes is taken from its language's base in the history. sa_modern's `tools/data-files.py --stage` builds
    each language's whole `.gxt` from both, with `tools/gxt.py`, and the releases ship the five whole files. A change to
    a table that isn't in the tree is "base, then fix" as above: first the table's source from its base tag, then the
    change.
- **Languages:** PC has five (american, french, german, italian, spanish), all here. The US release has only
  american.gxt and spanish.gxt; french.gxt, german.gxt and italian.gxt come from the European PC 1.0 release (its
  installer's `data3.cab`; the same installer's american.gxt and spanish.gxt are the US files byte for byte).
- **The PlayStation 2's files.** sa_modern's PS2 Visuals setting ([#5791](https://github.com/Almamu/sa_modern/issues/5791))
  reads PS2 files where the PS2's look comes from them:
  - `data/timecycp.dat`, the PS2's time cycle (its `CTimeCycle::Initialise` reads `DATA\TIMECYCP.DAT`). PC 1.0 ships it
    too, unused, and the two are the same file byte for byte (sha256
    `34989779a9868a0e54f64edb2b5813d65eabe18f1ecf01bcbb9188a5a6964584`), so nothing is changed in it and it is read
    from the player's own game, as the other unchanged files. Its post effect alphas are 127 where `timecyc.dat` has
    255: the PS2's colour filter takes them as fractions of 128.

- **The PS2 asset set's fixes** (`ps2/`, [sa_modern#5949](https://github.com/Almamu/sa_modern/issues/5949)). sa_modern
  can read the player's own PS2 disc (PAL SLES-52541 v1.03) in place of PC's map and models. Where one of the disc's
  text files needs a fix, the fixed file is here whole under `ps2/`, at its path on the disc
  (`ps2/DATA/MAPS/INTERIOR/GEN_INTB.IPL`), and the releases ship it as `ps2/...` in the game's folder, which the game
  reads before the disc's. Nothing else of the disc is here.
  - **The base is the disc**, which isn't in the repository: `ps2/originals.sha256` lists the sha256 of every text
    file of its `DATA` folder (164 files: not the images, `MAIN.SCM` or the save icons), at their `ps2/` paths.
  - **Every fix is "base, then fix":** the first commit adds the disc's file as it is (subject `base: <path> from the
    PS2 disc`), which has to have the listed sha256, the second makes the fix; rebase-merged, as above. sa_modern's
    `data-files.py --check` holds both.

- **sa_modern's own files.** A file PC 1.0 doesn't have, which sa_modern's game reads, is here as a new file: no base,
  and `data-files.py --check` lists it as new. Its header says what it is and how it's made.
  - `data/prelit_buildings.dat` ([sa_modern#5993](https://github.com/Almamu/sa_modern/issues/5993)): the world models
    whose prelight-only atomics PC 1.0's DFFs left without the building pipeline, where the PS2's DFFs (PAL
    SLES-52541 v1.03) mark them with it. sa_modern draws them with their prelight, as the PS2 does, and lights them
    as PC did without the file. Written by sa_modern's `tools/prelit-models.py` from both games' images.

No archive is here, only the entries a fix changes, inside the map fixes pack.
