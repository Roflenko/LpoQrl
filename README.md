> 📖 **Русская версия:** [README.ru.md](README.ru.md)

# Lpo Qrl (Lepo Cherel)

- Lpo xz / Leporic (Leporidae language / Leporish) = short language without homophones and homographs
- Qrl (Cherel) = fantasy world (planet) for practicing Leporish as part of a survival game with voice synthesis

![flag.png](Lpo_flg.png)

## possible benefits:
- compactness of writing: about 2 times shorter than English with same keyboard layout
- each pronunciation have a surjection to a single spelling
. there is pronunciation standard + newbie/marginal allophones
- no homonims: none in dictionary + words are immutable as glyphs
- simple dictionary work: seek words as they are
- simple voice and song synthesis
- compact 1-byte math in font

## usage niches:
- stenography with good recognition
- compact schematography
- compact engineering naming, for example in programming
- potentially international language with centralized dictionary
- lore and gaming community

## possible disadvantages as an international language:
- uncommon reading: epentheses, reassignment of Latin, optional softness
. it is consequence of readability of any letter cluster on English keyboard
. specifically softening "я,ю,ё" to diversify vowels in combinations
- low redundancy: a single letter error often changes the meaning
. it is consequence of compactness
- important to distinguish word boundaries (pauses/stresses) by ear
. due to the compactness of words, the meaning is more difficult to understand when spaces are removed

# How to use:
## Core files for using the language:
- **«0 Lpo.txt»**: a dictionary with grammar rules and examples, with lemmas sorted by semantic categories. The language is intentionally limited to a single-byte Win1251 encoding. If you cannot open it in this encoding, use the file **«0 Lpo UTF8.txt»**.
- **«0 Lpo.png»**: the geometry of the alphabet and auxiliary symbols.
- **«An.ttf»**: a font with the required character geometry. Aligned to the pixel grid for 9pt at 96 DPI. There is also a monospaced version **«An1.ttf»** and a more conservative variant **«Run.ttf»**.

## Help for a newbie:
- [Toki-Ponid of Leporish](/LpoTokiPona/LpoTokiPona.pdf)
- [Leporish in Tables](<1 Lpo tbli.pdf>)

## Windows reader:
**«Lpo Vok.exe»**: works with the **«0 Lpo.txt»** file in the local directory and uses the installed **«An»** font. The source code is provided as a single file **«Lpo Vok.cpp»** in the **«tuli»** folder, WinAPI C++.

### Settings menu translation («st»):
- **«uv ol okn»** = always on top
- **«oi fh vd»** = whole word only
- **«xrb sns»** = case sensitive
- **«rld vok»** = reload dictionary

## [Android reader](/Lpo_Android):
The APK file is the app itself (no digital signature, sorry). The archive contains the core source code (Kotlin, Android Studio). This app requires the UTF8 version of the dictionary.
### Settings menu translation:
- **«lod vok»** = load dictionary
- **«rld vok»** = reload dictionary
- **«oi fh vd»** = whole word only
- **«xrb sns»** = case sensitive
- **«iho»** = exit

## [Additional translation examples in the «trs» folder](/trs)

## [Tools in the «tuli» folder](/tuli):
Developer tools and source code for dictionary analysis and editing. The programs read the dictionary from **«1.txt»** in the local directory.
Main files:
- **«1 qk vok fom.cpp»** - checks whether lemma lines contain the separator «==» and appends the final «=» if missing.
- **«2 omon & vd em.cpp»** - checks common words and their allomorphs for homonyms, and counts the total number of lemmas and allomorphs.
- **«3 nim em.cpp»** - counts the total number of lemmas.
- **«4 lbl bzd kmbi do 3bkv.cpp»** - marks occupied 1..3 letter word combinations and saves them to **«2.txt»**.
- **«5 bv stt.cpp»** - calculates alphabet letter frequency statistics across all lemmas and allomorphs.
- **«Lpo.h»** - contains a set of C++ macro definitions that replace common expressions with Leporish words.

## [Cherel World](/Qrl):
Priority for the development of a fantasy life simulator game. Working title: "Fat Lizard": lizards were the first creatures created by the goddesses on the planet Cherel; you can play as a lizard; you can gain fat to accumulate mana. Other planned features:
- An open sandbox world with events, small settlements, construction, and a physical economy.
- Single-character control in the main mode, first- or third-person, squad management.
- Flora and fauna editor.
- Monster hunting, settlement defense.
- Leporish voice synthesis, possibly a primitive AI that understands free-form text in limited Leporish.
- Option to completely switch the interface to Leporish.
