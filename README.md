<div align="center">

<img src="https://raw.githubusercontent.com/novel-realm/.github/main/profile/logo.png" alt="Novel Realm logo" width="96"/>

# Novel Realm extensions

### The sites the Novel Realm app reads

[![Check](https://img.shields.io/github/actions/workflow/status/novel-realm/extensions/check.yml?branch=main&label=Check&labelColor=27303D)](https://github.com/novel-realm/extensions/actions/workflows/check.yml) [![App](https://img.shields.io/github/v/release/novel-realm/Novel-Realm?label=App&labelColor=27303D&color=36599F)](https://github.com/novel-realm/Novel-Realm/releases/latest) [![Discord](https://img.shields.io/discord/1583427588368634014?label=Discord&labelColor=27303D&color=5865F2&logo=discord&logoColor=white)](https://discord.gg/dSVEQmu8nW)

</div>

## Sources

| | Source | Languages |
|---|---|---|
| <img src="icons/archiveofourown.png" alt="" width="32"/> | [Archive of Our Own](https://archiveofourown.org) | English, French |
| <img src="icons/bacalightnovel.png" alt="" width="32"/> | [Baca Light Novel](https://bacalightnovel.co) | Indonesian |
| <img src="icons/chikari.png" alt="" width="32"/> | [Chikari](https://chikari.moe) | English |
| <img src="icons/novelbin.png" alt="" width="32"/> | [NovelBin](https://novelbin.com) | English |
| <img src="icons/novelfrance.png" alt="" width="32"/> | [NovelFrance](https://novelfrance.fr) | French |
| <img src="icons/royalroad.png" alt="" width="32"/> | [Royal Road](https://www.royalroad.com) | English |
| <img src="icons/wattpad.png" alt="" width="32"/> | [Wattpad](https://www.wattpad.com) | English, French |

Missing a site, or one that stopped working? Ask in the source requests of the [Novel Realm Discord](https://discord.gg/dSVEQmu8nW).

## About

The extensions of [Novel Realm](https://github.com/novel-realm/Novel-Realm): the files that tell the engine of the Android app how to read each novel site. The app downloads them silently from the raw files of the `main` branch of this repository, starting with `index.json`, and keeps the copy bundled in its APK as the fallback; the API reads the same index. A change merged here reaches every phone at its next refresh of the index, without a release of the app.

The app repository pins this one as the submodule `extensions/`: its APK bundles the pinned files, and its test `ExtensionsFolderGateTest` decodes each of them with the engine of the app. A site file that needs Kotlin the app does not have yet raises its `minAppEngine`, and ships once a release of the app brings that engine.

## Layout

| Path | What it holds |
|---|---|
| `index.json` | Every theme and site file with its revision and the sha256 of its bytes, the logo of each site with the sha256 of its own, and `userAgentChromeFloor`, the lowest Chrome version the user agent of the app announces to the sites |
| `themes/<key>.json` | The defaults of a site template, such as Madara, shaped by `schema/theme.schema.json` |
| `sites/<language>/<key>.json` | One site: its name, language and address, then what it changes in its theme or the Kotlin class of the app that reads it, shaped by `schema/site.schema.json` |
| `icons/<brand>.png` | The logo of a site, a square PNG or WebP of 192 by 192 pixels that its site file names in `icon`; the languages of one site share one logo |
| `schema/` | The JSON Schemas of the index, of a theme file and of a site file |
| `build-index.mjs` | Checks each file against its schema, then rewrites `index.json` from the files, with Node and no dependency |
| `validate-schema.mjs` | The check of a file against its schema that `build-index.mjs` runs, with the zones of java.time |

Every file carries three integers. `schema` is the shape of the file, and an app refuses a shape newer than it knows. `revision` is the version of its content. `minAppEngine` is the oldest engine of the app that has the Kotlin the file needs: an older app shows the site as unavailable rather than broken.

## Change a file

1. Edit the theme or site file, and raise its `revision` by one.
2. Run `node build-index.mjs` in this folder, which refuses a file its schema refuses, such as an unknown key or a zone java.time does not know, and a file whose bytes changed while its revision did not.
3. Commit the file with `index.json`.

`node build-index.mjs --check` fails, writing nothing, when `index.json` is not what the script would write. The CI of this repository runs `node build-index.mjs --check` on every push and pull request. In the app repository, the unit test `ExtensionsFolderGateTest` decodes every file of the pinned copy and checks the sha256 and the revisions of the index.

> [!NOTE]
> A site file holds only what differs from its theme. Its `overrides` merge onto the theme `defaults` key by key, and its `vocabulary` and `filters` onto those of the theme; a list is replaced, extended with `{"add": [...]}` or replaced with `{"set": [...]}`, and a key set to `null` takes the value back to the default of the engine.

## Logos

A site file names its logo in `icon`, such as `"icon": "icons/royalroad.png"`, and the index lists it with the sha256 of its bytes. The APK carries the logos with the site files, and a refresh of the index downloads a logo whose bytes the app lacks; a logo that fails to download keeps the copy at hand, and a site without one shows its letter. `build-index.mjs` refuses a logo that is not a square PNG or WebP of 192 pixels, and a file of `icons/` that no site names. A logo is taken once from the site itself, its touch icon or the large icon of its home page or web manifest, or, when the site offers nothing of 96 pixels or more, from the mark Wikimedia Commons hosts, the square symbol rather than the wordmark; it is brought to 192 pixels, centred on transparent padding when it is not square, and compressed without loss. To take a logo down, remove `icon` from the site files, raise their revision, delete the file of `icons/` and rebuild the index: a site the newest index lists without a logo shows its letter on every phone.

| Logo | Sites | Source | Licence |
|---|---|---|---|
| `icons/bacalightnovel.png` | `bacalightnovel` | https://bacalightnovel.co/wp-content/uploads/2022/09/cropped-fav-192x192.png | Mark of Baca Light Novel |
| `icons/chikari.png` | `chikari` | https://chikari.moe/icon-192.png | Mark of Chikari |
| `icons/novelbin.png` | `novelbin` | https://novelbin.com/apple-touch-icon.png, 180 pixels brought to 192 | Mark of NovelBin |
| `icons/novelfrance.png` | `novelfrance` | https://novelfrance.fr/icons/icon-192x192.png | Mark of NovelFrance |
| `icons/royalroad.png` | `royalroad` | https://www.royalroad.com/icons/android-chrome-192x192.png | Mark of Royal Road |
| `icons/archiveofourown.png` | `archiveofourown`, `archiveofourown-fr` | [File:Logo Archive of Our Own.svg](https://commons.wikimedia.org/wiki/File:Logo_Archive_of_Our_Own.svg), the red figure mark, centred on a square | GPL on Commons, by Archive of Our Own; a mark of the Organization for Transformative Works |
| `icons/wattpad.png` | `wattpad`, `wattpad-fr` | [File:Wattpad Logomark Orange (RGB HR).png](https://commons.wikimedia.org/wiki/File:Wattpad_Logomark_Orange_%28RGB_HR%29.png), the "W" mark, centred on a square | Public domain on Commons, as a simple mark; a trademark of Wattpad |

> [!NOTE]
> Each logo is the mark of its site and belongs to its owner. Novel Realm uses it only to name the source it reads, as Mihon's extensions and LNReader's plugins show theirs, and removes it at the request of the site.

## Themes

| Theme | Engine | Sites |
|---|---|---|
| `themes/madara.json` | `madara`, ported from keiyoushi's Madara | The WordPress sites of the Madara theme and its WP Manga plugin, their works of text |
| `themes/lightnovelwp.json` | `lightnovelwp`, from the facts of LNReader's lightnovelwp template | The WordPress sites of the lightnovelwp theme, with their `/series/` page |

A theme file gives its engine in `engine.kind`, one of the closed list of the app, and the defaults, vocabulary and filters of its sites. A site that needs code beside its theme names a class of the app in `kotlin`, a subclass of the engine of its theme. [Extensions](https://github.com/novel-realm/Novel-Realm/blob/main/docs/features/extensions.md#themes-and-site-files) explains each setting, the named behaviours a file chooses from, and how to add a site.
