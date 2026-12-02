# SpeakStudio Voices

Voice library pulled from Google Drive (SpeakStudio → Voices) and reorganised for easy browsing.
**109 samples · ≈37 MB**

Old `Premium/` and `Regular/` folders are gone. Everything is grouped by **who the voice is**, not by tier:

```
speakstudio-voices/
├── male/        55 voices — English-language male voices (US, UK, Australian, South African)
├── female/      26 voices — English-language female voices
├── nigerian/    14 voices — Nigerian voices (male & female together)
├── foreign/     14 voices — non-English accents (Arabic, Persian, German, French, Portuguese, Russian)
└── manifest.csv      every file with category, gender, accent, size and review flag
```

All audio is **MP3** (44.1 kHz stereo); m4a sources are transcoded with LAME VBR q2 before being committed.
One legacy file is still WAV: `female/Rose - Interest Freeform Enhanced.wav`.

Rule applied: English and Nigerian voices are **not** foreign. `foreign/` only holds samples whose accent
is not English — Arabic, German, French, Portuguese, Russian.

## Breakdown

| Category | Total | Gender known | Needs review |
|---|---|---|---|
| `male/` | 55 | 51 male · 4 unknown | 5 |
| `female/` | 26 | 26 female | 7 |
| `nigerian/` | 14 | 10 male · 3 female · 1 unknown | 8 |
| `foreign/` | 14 | 10 male · 3 female · 1 unknown | 5 |
| **All** | **109** | | **25** |

## Highlights per folder

- **male/** — narrators & characters: Jack Bass (gritty storyteller), Clyde (vintage radio), Countdown Casey (radio DJ), Darrick Wilson, The Pharaoh 4, Wise Old Man, Tibrus Quickfoot, Carter (mystery), Jude (British podcaster), Lee (Australian), Tim Ferriss, Martin Jarvis, Lenny Henry, David Goggins, Trevor Noah.
- **female/** — Rose, Eliza, Ivy, Hope, Charlotte, Victoria, Rhea, Seer Morganna, Cruella, Bahni Turpin, Adeline, Kristen Potter, plus Sara Beery and Kasley Killam TED talk clips.
- **nigerian/** — Jamaldeen, Niyi Adelekan, Olaniyi Victor, Elrufai, Manasseh Mashi, Leo O Anifowose, Tanga Wanda, Ayomide FM NG, Dayo NG, olabisi FM NG, ololade, Flourish NG, Manaseh, My Voice.
- **foreign/** — Arabic (Arab knight, Arabic 3, Rayyan, Sofian, Naseer, Sari), Persian (Noushin), German (helmut, jonarsch, michheaal), French (Lison), Portuguese (Marcus), Russian (Stanislav), Spanish/Portuguese (Carlos).

## 25 files flagged for your ear

Gender/accent was inferred from names where the file name didn't say. These need a quick listen — the `needs_review` column in `manifest.csv` marks them:

`male/`: Expressive Narrator, Sage, Surrey, theeconomist, Philip Anthony Mitchell
`female/`: Cass, Ember, Adeline, Kelly Anne, Kristen Potter, Lisa Mirror, Mabel Granny
`nigerian/`: Ayomide FM NG, Dayo NG, Flourish NG, Leo O Anifowose, Manaseh, My Voice, olabisi FM NG, Tanga Wanda
`foreign/`: Arab knight, Arabic 3, Carlos, Naseer, Sari

To fix one, move the file and edit its row in `manifest.csv` — or open an issue with the filename and the correction.

## Adding a new voice

1. Drop the file in the folder it belongs to (`male/`, `female/`, `nigerian/`, `foreign/`).
2. Add a row to `manifest.csv` (category, gender, language_accent, size_kb).
3. Keep the naming pattern `<Name> - <Style/Use>.mp3` — it's how the library stays searchable.

## Provenance & usage

These are reference clips used for voice design in SpeakStudio. Some are cloned or captured voices of real people
(Bahni Turpin, Martin Jarvis, Lenny Henry, David Goggins, Trevor Noah, Tim Ferriss, Jefferson Fisher, TED speakers, Morgan Freeman, Kevin Spacey) and fictional characters
(Frank Underwood, Oliver Queen, Cruella). **This repo is public** — before reusing anything commercially, check
that you have the rights to the underlying voice, and consider keeping the repo private if the library is
internal-only.
