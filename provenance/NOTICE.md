# Hesiod: texts, rights and limits of this build

The reader's own page "Sources and limits", and "View sources" under each page, give every work's edition, transcription file, checksum, licence and changes. The full record is [data/SOURCES.json](../data/SOURCES.json); the licence text is [data/LICENSE.md](../data/LICENSE.md).

## In short

- **Greek text of 3 works:** The Greek transcription is shared by the Perseus Digital Library (canonical-greekLit) under CC BY-SA 4.0; this reader’s text files are shared under the same licence. Changes: the transcription’s TEI XML was cut into the edition’s numbered lines for this reader, with the editor’s deletions, supplements and gaps shown as [ ], ⟨ ⟩ and ⟨…⟩. No word of the transcription was changed in any work of this reader. These changes are not endorsed by the distributor.
- **Attribution:** Perseus Digital Library, Tufts University, https://www.perseus.tufts.edu/. Licence: Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0), https://creativecommons.org/licenses/by-sa/4.0/.
- **Greek text only:** the reader adds no translation, commentary or apparatus.
- **Word tables:** nothing of a dictionary is part of this site. When a word is tapped, the reader fetches the Greek word tables for the words of its line from the GoLearn Language Store on Hugging Face (https://huggingface.co/datasets/GoLearn/language-store), folder `lexicon/el/word`, at the fixed revision `fcc9dbee4a47b927de18384fe8efb74de7b4b012` (its manifest's SHA-256 `42a8df7c284d4e32f578cbbca753c2f8d16e2e370844cd46748eca12fda2191b`); files once fetched are kept in the browser. The reader is also set to the store revision `24b7b982479578277329eb103245a65c08ff2794` for any other request to the store: it is the revision these word tables were made from (their NOTICE.md: "Made from the store revision 24b7b982479578277329eb103245a65c08ff2794"); reading and tapping make no request to it, and none was made in any measured run. If the tables cannot be fetched, the word is not looked up and nothing is recorded.
- **Sources of the word tables** (the store's rights/el.md and lexicon/el/word/NOTICE.md at that revision): Wiktionary contributors, via kaikki.org, Ancient Greek tables (https://kaikki.org/dictionary/Ancient%20Greek/) and Modern Greek tables (https://kaikki.org/dictionary/Greek/: a small part of them, the Modern rows the reader uses when it reads these texts, is in the word files fetched at a tap, so a card can show a Modern Greek reading and then names these tables among its sources; the full Modern Greek tables of a word are fetched when its card's Variants panel or Go deeper is opened, or when reading a word needs a Modern row that the small part leaves out), CC BY-SA 4.0; MorphGNT (James K. Tauber and contributors, https://github.com/morphgnt/sblgnt), morphology CC BY-SA 3.0, over the SBL Greek New Testament (Society of Biblical Literature and Logos Bible Software), text CC BY 4.0; glosses from the Dodson, Abbott-Smith and Strong's lexicons, public domain. The reader works out its set of common words at each tap from the fetched MorphGNT rows; nothing lexical is compiled into the site. Share-alike: the tables are those sources' rows regrouped by written form, and each row stays under its source's licence.
- **“Instances in literature” on the word card:** counts and places from the GoLexicon index, in the same store, folder `lexicon/el/occurrences`, at the fixed revision `97d6c625f1813480a838b44014da71e8fb9ee9e3` (its manifest’s SHA-256 `d57185b67adb2b1c523ae43b818625d76b6e6a282140f27d98bb3b99e51fe7b9`), CC BY-SA 4.0. Nothing of it is part of this site. It is fetched only when that section of a card is opened: the manifest and a file of counts (a second one when a word is counted under another spelling), then a file of places when a text’s row is opened. It holds no running text. Every edition and word analysis it was made from is credited in its rights.json: https://huggingface.co/datasets/GoLearn/language-store/blob/97d6c625f1813480a838b44014da71e8fb9ee9e3/lexicon/el/occurrences/rights.json. A count marked “likely” comes from a method not checked on that text, and a “possible” place may be another word.
- **Fonts:** EB Garamond and the other faces under `fonts/`, SIL Open Font License 1.1 (fonts/FONTS.md and the licence files beside it).
- **Print-verified corrections:** 0. No word of the transcription was changed.

## Rights

- Printed edition: treated as in the public domain in the United States because it was first published in 1914, before 1931; out of copyright where protection runs for the editor's life and 70 years (the latest editor died in 1924).
- Transcription: Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0), as above.
- This is the project's own evidence, not legal advice; no lawyer has reviewed it.

## Statement of changes (as in the reader)

The Greek transcription is shared by the Perseus Digital Library (canonical-greekLit) under CC BY-SA 4.0; this reader’s text files are shared under the same licence. Changes: the transcription’s TEI XML was cut into the edition’s numbered lines for this reader, with the editor’s deletions, supplements and gaps shown as [ ], ⟨ ⟩ and ⟨…⟩. No word of the transcription was changed in any work of this reader. These changes are not endorsed by the distributor.

## Limits stated by the reader

This reader adds no translation, commentary or apparatus. Line numbers are the transcription’s own: some numbers are skipped (Works and Days has no line 310, the Shield of Heracles no line 298) and some lines carry a letter (929a); no line of the transcription is left out where a number is skipped. Nothing here has been reviewed by a specialist. Rights, as this project’s record states them: each printed edition is treated as in the public domain in the United States because it was first published before 1931, and as out of copyright where protection runs for the editor’s life and 70 years (the latest editor died in 1924). The digital transcription is shared under CC BY-SA 4.0. This is the project’s own evidence, not legal advice, and no lawyer has reviewed it. Each work’s upstream repository, file name, CTS URN and file checksum are in the full source record; the upstream commit is not recorded for any work.

## Works

### Theogony (Θεογονία)

- CTS URN: `urn:cts:greekLit:tlg0020.tlg001.perseus-grc2`
- Printed edition: Hugh G. Evelyn-White, editor. Loeb Classical Library. 1914.
- The edition as the transcription's header states it: Hesiod Hesiod, the Homeric Hymns and Homerica Hugh G. Evelyn-White London William Heinemann Ltd. New York The Macmillan Co. 1914 Loeb Classical Library Internet Archive
- Transcription: PerseusDL/canonical-greekLit (https://github.com/PerseusDL/canonical-greekLit), file `tlg0020.tlg001.perseus-grc2.xml`; the upstream commit is not recorded, so the file is identified by its SHA-256
- File `tlg0020.tlg001.perseus-grc2.xml`, SHA-256 `38e9b3a974b412d2f8a5f899bb744693f83d0e4beefa4247eac044c2ff758baf`
- Rights: treated as in the public domain in the United States because it was first published in 1914, before 1931; out of copyright where protection runs for the editor's life and 70 years (the latest editor died in 1924)
- Corrected readings: 0

### Works and Days (Ἔργα καὶ Ἡμέραι)

- CTS URN: `urn:cts:greekLit:tlg0020.tlg002.perseus-grc2`
- Printed edition: Hugh G. Evelyn-White, editor. Loeb Classical Library. 1914.
- The edition as the transcription's header states it: Hesiod Hesiod, the Homeric Hymns and Homerica Hugh G. Evelyn-White London William Heinemann Ltd. New York The Macmillan Co. 1914 Loeb Classical Library Internet Archive
- Transcription: PerseusDL/canonical-greekLit (https://github.com/PerseusDL/canonical-greekLit), file `tlg0020.tlg002.perseus-grc2.xml`; the upstream commit is not recorded, so the file is identified by its SHA-256
- File `tlg0020.tlg002.perseus-grc2.xml`, SHA-256 `c4dbbdc589215e72ae1b6e5ed481c38e2aa396999cb993b9960d3a3c2f189672`
- Rights: treated as in the public domain in the United States because it was first published in 1914, before 1931; out of copyright where protection runs for the editor's life and 70 years (the latest editor died in 1924)
- Corrected readings: 0

### Shield of Heracles (Ἀσπὶς Ἡρακλέους)

- CTS URN: `urn:cts:greekLit:tlg0020.tlg003.perseus-grc2`
- Printed edition: Hugh G. Evelyn-White, editor. Loeb Classical Library. 1914.
- The edition as the transcription's header states it: Hesiod Hesiod, the Homeric Hymns and Homerica Hugh G. Evelyn-White London William Heinemann Ltd. New York The Macmillan Co. 1914 Loeb Classical Library Internet Archive
- Transcription: PerseusDL/canonical-greekLit (https://github.com/PerseusDL/canonical-greekLit), file `tlg0020.tlg003.perseus-grc2.xml`; the upstream commit is not recorded, so the file is identified by its SHA-256
- File `tlg0020.tlg003.perseus-grc2.xml`, SHA-256 `73e7b06bc41b8ad1705b20af5a5d41067652568554fc143a43aa5705f5a53c11`
- Rights: treated as in the public domain in the United States because it was first published in 1914, before 1931; out of copyright where protection runs for the editor's life and 70 years (the latest editor died in 1924)
- Corrected readings: 0

## Changes

The transcription's TEI XML was cut into the edition's numbered lines for this reader: the edition's own deletions, supplements and gaps are shown as [ ], ⟨ ⟩ and ⟨…⟩, never applied. No other word was changed. The changed files are offered under the licence of their source, CC BY-SA 4.0. These changes are not endorsed by the source's makers.
