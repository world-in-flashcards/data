# World in Flashcards: the content rules

These are the rules the tables in this repository follow: what each field holds, which source decides, and what
happens where sources disagree or say nothing. A table cell names the rule it follows by its name and date, for
example *"the none-found convention of 2026-09-30"* or *"the Saba ruling"*. This file is where to look the rule
up. [The index of rule names](#index-of-rule-names) at the end lists every name the cells use, and [the
index by date](#index-by-date) lists every date.

**Who ruled.** Every ruling here was made by the project's owner, Jens Nordmark (@nordmarj). Rulings from
before 2026-09-17 were not yet signed in the tables; they are attributed to him here too. A rule called a
*convention* was not ruled on a case. It is how a field is written, and it applies without asking.

**Overturned rules.** Only the current rule is given. Where a cell may still name the rule it replaced, one
clause says what that rule was and when it was overturned.

**Examples.** Where a rule names a card (Saba, Kyiv, Potosí), the card is an example of the rule. The ruling on
that one card is in that card's `#why`.

## Contents

1. [Reading the tables](#reading-the-tables)
2. [Principles that cut across fields](#principles)
3. [Identity: codes, keys and GUIDs](#identity)
4. [The note fields](#fields)
5. [Names](#names)
6. [Languages](#languages)
7. [Category and status](#category-and-status)
8. [Capitals](#capitals)
9. [Pronunciation (IPA)](#ipa)
10. [Audio](#audio)
11. [Registry fields: ISO codes, currency, calling code, ccTLD](#registry-fields)
12. [Captions, notes and `mem`](#captions-notes)
13. [Flags and emblems](#flags-and-emblems)
14. [Masking lettering that names the answer](#masking)
15. [Maps](#maps)
16. [Disputed areas and claims](#disputed)
17. [Defunct units](#defunct)
18. [Continents and tags](#tags)
19. [Sources and citing](#sources)
20. [The Currency notes](#currency-notes)
21. [The Physical Feature notes](#feature-notes)
22. [Index of rule names](#index-of-rule-names)
23. [Index by date](#index-by-date)

---

<a id="reading-the-tables"></a>
## 1. Reading the tables

<a id="dash-sentinel"></a>
### `-`, an empty cell, and `#why`

- **`-` means deliberately blank**: someone decided the field has no value for this card. **An empty cell
  means no one has decided yet.** It is not an instruction to blank the field.
- **A non-empty cell wins. Where the cell is empty, the value derived from the datasets stands.**
- **`#why` gives the reason for each value, field by field.** It says what the value is, which sources say
  so (with their cites and quotes), what each source gave, the reasoning, the rule that decided it, any doubt,
  and how to redo the check (ruled 2026-11-17 by Jens Nordmark (@nordmarj)).
- **A value whose reason names a person is that person's ruling.** A later reading does not overwrite it. A
  reader who thinks it is wrong raises a question.
- **"By hand"** means a decision made by looking at the source or the picture, not by a script. **"By hand, by
  an agent"** means work an AI assistant did under these rules, which no person ruled on (ruled 2026-11-17 by
  Jens Nordmark (@nordmarj)).

<a id="verdicts"></a>
### Questions and their verdicts

`questions.tsv` holds one question per cell. Its `verdict` is one of these:

| verdict | meaning |
|---|---|
| empty | open |
| `resolved` | answered |
| `not-a-problem` | the sources differ, and our value is right as it stands |
| `no-answer` | no source can settle it |
| `deferred` | waits, still treated as open |
| `reject` | the picture is refused for this card, and recorded in `rejected.tsv` so it is never staged again |
| `replace` | the picture is replaced by the file the question names |
| `both` | both pictures belong on the card (a seal and a coat of arms) |

- **An open question holds back the value or file that would settle it** (2026-09-25). A person's
  `choices.tsv` row releases a held-back file.
- **A question may be closed where the value or file already there stands** (ruled 2026-09-30 by Jens
  Nordmark (@nordmarj)). The close quotes the page that shows it.
- **A `reject` outranks every choice.** A question that is no longer raised is kept and marked, never
  deleted.

---

<a id="principles"></a>
## 2. Principles that cut across fields

<a id="adjudicated"></a>
- **Every value is adjudicated** (2026-09-15). A cell holds a decided value, not a copy of one dataset. Its
  `#why` names the sources compared.
<a id="never-names"></a>
- **Nothing is keyed on a display name.** Joins between datasets are made on codes, on ids, or on geometry,
  never on a name. Names are ambiguous, contested, and they change.
<a id="no-authority"></a>
- **No dataset is an authority.** Each boundary dataset, Wikidata, GeoNames, Flags of the World and Heraldry
  of the World is evidence to weigh against the others. Each has measured defects. A dataset line never
  outranks a page that contradicts it.
<a id="silence"></a>
- **A silent source is not evidence.** Where a source has nothing, the data is missing. Only a source that
  *says* there is none counts as saying so.
<a id="seed"></a>
- **A seed is not laundered into evidence** (ruled 2026-09-20 by Jens Nordmark (@nordmarj)). A value
  imported unchecked says so ("NOT RESEARCHED", "nobody has checked it") and lists the raw words.
<a id="too-few"></a>
- **Too few is better than too many.** Where a rule sets a bar (a language, a capital, a picture), a value
  that does not clearly pass is left out.
<a id="file-outranks-ruling"></a>
- **A file always outranks a no-image ruling.** A ruling that a region has no flag stands only until a file
  is found.
<a id="dropped-seed-rule"></a>
- **A seed ruling dropped on evidence is never written back** (ruled 2026-09-27 by Jens Nordmark (@nordmarj);
  *the dropped-seed rule*). Where evidence about one unit showed a flag in use, its no-flag ruling from the seed
  is removed and listed in `no_image_overturned.tsv`; re-seeding skips it. The seed's note about the rest of the
  country stays as it was read.
<a id="does-more"></a>
- **Licence terms never cost function.** Where two sources are equally correct, the one that does more is
  taken (the deeper tier, the more current data), never the one with the freer licence. The exception is the
  pictures the deck ships, which must be shareable ([the licence ruling](#licence-ruling)).
<a id="no-special-case"></a>
- **No region is special-cased to make one card look right.** A card that seems to need a special case
  shows that the rule is wrong, so the rule is what gets changed.

---

<a id="identity"></a>
## 3. Identity: codes, keys and GUIDs

<a id="codes"></a>
### Card codes

- A country card is keyed on its **ISO 3166-1 alpha-3** code. <a id="non-iso-codes"></a>**A unit without one
  keeps the code its dataset gives** (Natural Earth's, as `KOS` or `CYN`; GADM's `XAD`): having no ISO code is
  no reason to refuse a unit. **A code is minted, in ISO's user-assigned range `XAA`–`XZZ`, only where no
  dataset gives one**, checked against every code the datasets and the tables hold: `XTR` (Transnistria), `XQ*`
  (the Antarctic claims, 2026-10-03), `XQN` and `XRK` (accepted 2026-10-04 by Jens Nordmark (@nordmarj)), `XNI`
  (Null Island).
- A subdivision card is keyed on its **ISO 3166-2** code wherever the code is agreed by the datasets,
  confirmed by a reading, or ruled. Otherwise it keeps its **GADM `GID_1`** (ruled 2026-10-21 by Jens
  Nordmark (@nordmarj): "Cards move to ISO codes wherever possible"; *the card-code rule*). `gadm_iso.tsv`
  records which GADM unit each ISO-keyed card is drawn from. The GID stays the join key to GADM.
  <a id="svalbard-code"></a>**Svalbard keeps `SJM.2_1`** (ruled 2026-10-21 by Jens Nordmark (@nordmarj)): its only
  register code, `NO-21`, sits under Norway's alpha-2, so as a card code it would file Svalbard under Norway; its
  ISO field still shows `NO-21`.
- <a id="crosswalk-key"></a>**A subdivision's agreed key is one code from every dataset that draws the unit**
  (2026-09-14): the units are matched on geometry, never on a name, and each dataset's code is first cleaned of
  renamed codes and of Natural Earth's wrong codes; the code must be one the register holds or a provisional one.
  **Two different codes is no key**, a majority being a silent pick, unless a refusal says which dataset's codes
  sit on the wrong ground and why. A code keying two units keys neither.
- <a id="renamed-codes"></a>**A code the register has withdrawn and replaced is read as the register's current
  code** for the same unit wherever a dataset ships it (2026-09-11), keyed on the defective code. A dataset's valid
  code on the wrong ground is corrected only where position shows it (which capital lies inside which polygon),
  never by name.
- <a id="provisional-codes"></a>**A code that a current source uses before ISO does is used provisionally**
  (2026-09-14; *the provisional-code rule*). This can be an official number or an invented code, and it is
  replaced by ISO's code once ISO assigns one. <a id="claimant-codes"></a>**A claimant card's code is never
  replaced** (ruled 2026-10-08 by Jens Nordmark (@nordmarj)): `RU-KRY`, `RU-SVS`, `RU-DON`, `RU-LUG`, `RU-ZAP`,
  `RU-HRS` and `VE-GE` name a claim on ground the register files under another country, and the code is the
  card's identity. Madagascar's 24
  regions, which no register codes, take `MG-<n>`, n the number of the region's OCHA COD-AB P-code, matched to
  the drawn region by geometry (2026-09-16). China's prefecture-level units take `CN-` and the first four digits of
  the national division code, `CN-4403` for Shenzhen (ruled 2026-12-23 by Jens Nordmark (@nordmarj)). The 33
  ceremonial counties of England that no ISO code matches in area take `GB-C` and three letters, which no card shows
  (ruled 2026-12-30 by Jens Nordmark (@nordmarj)).
- **A ruled code wins over the agreed key** (ruled 2026-09-30 and 2026-10-21 by Jens Nordmark (@nordmarj)).
  Bonaire, Saba and Sint Eustatius show `BQ-BO`, `BQ-SA` and `BQ-SE`; Svalbard shows `NO-21`. A unit whose
  ground a repair redrew keeps the register's code (`BS-SW`, `GN-K`, `GN-N`, `KW-KU`).

<a id="entity-keys"></a>
### Entity keys and note GUIDs

Ruled 2026-10-20 by Jens Nordmark (@nordmarj).

- `entities.tsv` gives every card an **opaque project key** (`T000001`, … for a region, `C` for a currency, `P` for a
  physical feature), its current code, its **note GUID**, and its status (`live` or `defunct`). A key is never
  reused.
- **The GUID is frozen.** It is the value that the old derivation gave for the code on the day the key was
  minted, and it is never recomputed. Anki uses it to update a note instead of duplicating it. A card with no
  row in `entities.tsv` is refused.
- <a id="same-entity"></a>**A unit keeps its key while it continues.** A unit that is renamed, re-coded, has its
  boundary adjusted, or loses ground to a new unit keeps its key and its GUID. A new unit takes a new key. A
  unit that is dissolved, or split into equal parts, is retired, and its successors are new.
- `code_history.tsv` records every code change: the old code, the new code, the date, the kind of change, the
  ruling and the evidence.

<a id="geometry-rule"></a>
### The geometry rule (code changes)

Ruled 2026-10-22 by Jens Nordmark (@nordmarj), for the cases where no ruling said whether a former code's unit
continues. The old unit is compared with today's units:

- Several of today's units lie within it (each at least 90% inside): it was **split**.
- Exactly one unit lies within it: that unit **continues it** (re-coded), less the ground it lost.
- It lies wholly inside one unit, with at least 95% overlap both ways: **re-coded**. With less overlap:
  **merged**.
- It has no counterpart: **defunct**.

---

<a id="fields"></a>
## 4. The note fields

These are the fields of the note type `Region (World in Flashcards)`; [currencies](#currency-notes) and [physical
features](#feature-notes) have note types of their own. **New fields are appended, never inserted**, because Anki stores
a note's values as a positional list. **A card exists only where its source field is filled**, so a note with
only a map and a name gives one card.

| field | holds | written |
|---|---|---|
| `placeEng`, `placeOri` | the English and the native name ([Names](#names)) | in the table; else derived |
| `capitalEng`, `capitalOri` | the capital's English and native name ([Capitals](#capitals)) | in the table |
| `placeIPA`, `capitalIPA` | the pronunciation of the native names ([IPA](#ipa)) | in the table |
| `descFlag1..5`, `descEmblem1..2` | captions ([Captions](#captions)) | in the table; the level label is generated |
| `flagMeaning1..5`, `emblemMeaning1..2` | why each picture looks as it does ([Picture meanings](#picture-meanings)) | in the table |
| `flag1..5`, `emblem1..2`, `…Full` | the pictures, masked on the question side and unmasked in `…Full` | generated from files |
| `map`, `questionMap`, `mapCredit` | the map, the map for the tap-the-region card, and its OpenStreetMap credit | generated |
| `note` | short context the answer needs ([The note field](#note-field)) | in the table |
| `language`, `otherLanguages` | the languages of the native names, and the region's other languages ([Languages](#languages)) | in the table |
| `category`, `status` | the unit type, and the political status ([Category and status](#category-and-status)) | in the table; else derived |
| `admin` | the parent country's card name: the same string as the parent card's `placeEng`, without its qualifier | generated from the parent code |
| `mem` | the learner's own field | never written by the project |
| `source` | the licence trail: map, pictures, audio, and the sources the values cite | generated |
| ISO code fields, `currency`, `callingCode`, `ccTld` | registry values ([Registry fields](#registry-fields)) | ISO codes generated; the rest in the table |
| `capitalCoord`, `capitalDot` | the capital's coordinate, and its dot on the map | the coordinate in the table; the dot generated |
| `placeAudio`, `capitalAudio`, `placeEngAudio`, `capitalEngAudio` | recordings of the names ([Audio](#audio)) | generated from `audio.tsv` and `audio_eng.tsv` |

- **The English name is always shown** on the card, never hidden behind a button (ruled 2026-10-19 by Jens
  Nordmark (@nordmarj)).
- **`category` is editable** (ruled 2026-09-18 by Jens Nordmark (@nordmarj)). The boundary datasets are
  sources like any other.

---

<a id="names"></a>
## 5. Names

<a id="naming-policy"></a>
### The naming policy

Settled 2026-09-07, with later rulings below. No source wins by rule: a disagreement is settled per value, in
`regions.tsv`.

<a id="title-rule"></a>
#### The English name: the title rule

Ruled 2026-09-30 by Jens Nordmark (@nordmarj); refined 2026-10-01.

- **`placeEng` carries the unit type where the English Wikipedia article title does.** Examples:
  `Kagoshima Prefecture`, `Chelyabinsk Oblast`, `Kebbi State`, and `Chukotka Autonomous Okrug`. The title
  decides, not the lead's opening words. The type then also appears in `category`, and that repetition is
  accepted.
- **A type word taken from a lower-case title is capitalised**: `Assaba Region` (ruled 2026-10-01 by Jens
  Nordmark (@nordmarj)).
- **The title decides the name itself too**: `Świętokrzyskie Voivodeship`, not Holy Cross (ruled 2026-10-01 by
  Jens Nordmark (@nordmarj)). The title's dashes are kept. Its disambiguator (`, Argentina`, `(Honduras)`) is
  never part of the name.
- **The title wins over the rule "Helmand, not Helmand Province"**, which once added a type word only as the
  country's other cards did.
- **A title's word for the landform is not the unit's**: the Marshall Islands' municipalities are `Ailuk` and `Kili`, not
  Ailuk Atoll and Kili Island (ruled 2026-12-25 by Jens Nordmark (@nordmarj)).
- A released name follows its article when the article is renamed: Laâyoune's two articles became `Laayoune
  Province` and `Laayoune-Sakia El Hamra`, and the cards followed (ruled 2026-12-16 by Jens Nordmark (@nordmarj)).
- **A title shown to be a slip is corrected**, the reason in `#why`: `Santa Cruz de Succhabamba` and `Acobamba`, whose
  articles write Succhubamba and Acobomba (ruled 2026-12-29 by Jens Nordmark (@nordmarj)).
- A title that only spells out the kind of body is shortened to the name: `Alsace`, not European Collectivity of
  Alsace (ruled 2026-12-31 by Jens Nordmark (@nordmarj)).
- **The Gambia ruling** (2026-10-03, by Jens Nordmark (@nordmarj)): for the Gambia, the country's constitution
  and law outrank the title. The card is `North Bank Region` (the Local Government Act's name), not `North Bank
  Division` or `Kerewan`; the old name and the council go in `note`.

<a id="translate-transliterate"></a>
#### Translate what describes, transliterate what names

- A compass direction or other describing word is translated: `Kalimantan Timur` becomes `East Kalimantan`.
- A name is romanised, never replaced by an invented English form: `Gədəbəy` becomes `Gadabay`.
- **An established English exonym wins**: `Kyiv`, `Erbil`.

<a id="no-dataset-column"></a>
#### No dataset's English column is preferred wholesale

Natural Earth's `name_en` gives the same name to two units of one country more often than its local `name`
does. In Latvia, 21 municipalities share the `name_en` "Valmiera". So no source's English column wins by rule.

<a id="country-name-rule"></a>
#### A country card is named by its English Wikipedia title (the country-name rule)

Ruled 2026-09-14 by Jens Nordmark (@nordmarj).

- **A country card takes its English Wikipedia article title**: `China`, `United States`, `Timor-Leste`,
  `Cocos (Keeling) Islands`, `Northern Cyprus`.
- **The exception is a title that only disambiguates.** `Georgia (country)`, `Bailiwick of Guernsey`,
  `Republic of Ireland`, `Kingdom of the Netherlands` and `Collectivity of Saint Martin` keep our name.
- **The country card's name is the `admin` label of every subdivision**, so renaming a country relabels all of
  its cards.

<a id="western-sahara-ruling"></a>
#### A claimed state is not an alternative name (the Western Sahara ruling)

Ruled 2026-09-20 by Jens Nordmark (@nordmarj). A slash joins two names for **one** thing (`Corse / Corsica`).
It never joins a territory and a state that claims it. Western Sahara's card keeps its title, its `category`
and `status` read `disputed territory`, and the Sahrawi Arab Democratic Republic goes in `note`.

<a id="placeori-conventions"></a>
### The native name: the placeOri conventions

Conventions of 2026-09-15, as amended since.

- `placeOri` is the name **in the language and script of the place**: the country's script, and the
  language(s) that [the language rules](#languages) give.
- <a id="several-native-names"></a>**Where a dataset stores several native names in one cell, the card's seed
  takes the first**, unless the country or code is listed: Armenia's Armenian, Korea's Hangul, China's
  Simplified (the second), Heilongjiang's first, its cell being Simplified-first (2026-09-11). A cell in
  `regions.tsv` wins over the seed.
- <a id="short-form"></a>**The short-form convention** (2026-09-15; **overturned in part on 2026-10-01**). A
  native name used to be written without its type word (`Шумен`, not `Област Шумен`). It still is, wherever
  `placeEng` carries no type word. Where `placeEng` carries one, [the type-word rule](#type-word-rule) now
  applies.
- <a id="bare-adjective"></a>**The bare-adjective convention** (2026-09-15) is **overturned**. It wrote Russia's
  oblasts as a bare adjective (`Челябинская`). See [the type-word rule](#type-word-rule).
- A native name identical to the English one is still written. On a card in English alone, the native name is the English
  one, spelling included: `Kemps Bay` in both fields (ruled 2026-12-25 by Jens Nordmark (@nordmarj)).

<a id="type-word-rule"></a>
#### The type-word rule

Ruled 2026-10-01 by Jens Nordmark (@nordmarj).

- **Wherever `placeEng` carries the unit type, `placeOri` carries it too.** It is written in the native
  language, in the form and word order of the region's official name: `Челябинская область`, `محافظة مسقط`,
  `Provincia de Coclé`, `कोशी प्रदेश`, `จังหวัดเชียงใหม่`. On a bilingual row, both halves carry it.
- This overturns the bare-adjective convention, the 2026-09-15 ruling that Thailand's native names drop
  `จังหวัด`, and the dropping of `محافظة` and `प्रदेश`.
- North Macedonia's municipalities take `Општина` (ruled 2026-10-28 by Jens Nordmark (@nordmarj)).
- <a id="tamazight-ruling"></a>**The Tamazight ruling** (2026-10-03, by Jens Nordmark (@nordmarj)): an Algerian
  province's Tamazight half takes `ⵜⴰⵡⵉⵍⴰⵢⵜ ⵏ` before the card's own Tamazight name, which is otherwise left
  unchanged: `ولاية أدرار / ⵜⴰⵡⵉⵍⴰⵢⵜ ⵏ ⴰⴷⵔⴰⵔ`.
- Mauritius's districts are `District de X`: the French form from running text, capitalised as a name (ruled
  2026-10-04 by Jens Nordmark (@nordmarj)).

<a id="montenegro-ruling"></a>
#### The Montenegro ruling

Ruled 2026-09-14 by Jens Nordmark (@nordmarj). Montenegro's native names are written in **Latin script**: the
country card (`Crna Gora`), the capitals, and the municipalities (`Opština Bar`). The same ruling drops `市` from
Chinese capitals' native names and `시` from North Korean ones; Taiwan keeps `市`, matching its English `City`. Japanese
and South Korean capitals drop the word for city too: `大阪`, not `大阪市` (ruled 2026-12-28 by Jens Nordmark
(@nordmarj)).

<a id="local-language-name"></a>
#### Subdivisions use the language the country card uses

Ruled 2026-09-15. A subdivision's native name is in the local language that the country card uses, unless there
is a reason not to. Examples: Palauan (`Oreor`), Pijin (`Wes Provins`, keeping `Provins` as the sources write
it), Krio. A pronunciation of the old name is emptied with it.

<a id="ghana-convention"></a>
#### The Ghana convention

Convention of 2026-09-15, confirmed 2026-11-17 by Jens Nordmark (@nordmarj). In a country whose language is
English, `placeOri` is the English name, with its type word included: Ghana's `Oti Region`.

<a id="single-name-rulings"></a>
#### Rulings on single countries that set a convention

- <a id="stand-alone-convention"></a>**Sri Lanka, the stand-alone convention** (ruled 2026-09-26 by Jens Nordmark
  (@nordmarj)): every Sinhala `placeOri` takes the stand-alone form, ending in -ය where the name has one
  (අනුරාධපුරය), as the Election Commission lists the districts. The IPA follows that form. A Tamil spelling
  that changes a phoneme is judged case by case, by which form is the traditional one.
- **New Zealand** (ruled 2026-09-26 by Jens Nordmark (@nordmarj)): each region takes its own Māori name
  (Gisborne `Te Tairāwhiti`; Wellington `Te Upoko o te Ika a Māui`, not the city's name).
- **The Marshall Islands** (ruled 2026-09-26 by Jens Nordmark (@nordmarj)): the dictionary orthography,
  Marshallese only (`Jebwad`, `Ṃajeḷ`, `Mājro`).
- <a id="baikonur-ruling"></a>**The Baikonur ruling** (2026-09-21, by Jens Nordmark (@nordmarj)): a leased
  complex on another state's ground is named in the lessee's language, then the lessor's: `Космодром Байконур /
  Байқоңыр ғарыш айлағы`.
- **Peru** (ruled 2026-12-29 by Jens Nordmark (@nordmarj)): a native article title that stands alone against the
  official form and the other sources gives way: `Provincia de Antonio Raymondi`, `Provincia de Huanca Sancos`.
- **Nepal** (ruled 2026-12-29 by Jens Nordmark (@nordmarj)): a district's native name follows its Nepali article
  title, or the district offices' form where every office read agrees against the title (Eastern Rukum, Western Rukum,
  Kalikot).
- **The United Kingdom** (ruled 2026-12-29 by Jens Nordmark (@nordmarj)): a Scottish council area's Scots name is the
  one its English article gives. Six districts of Northern Ireland take their Irish names from the Local Government
  Boundaries Commissioner's provisional recommendations of 27 July 2021; no Irish name is built by grammar.
- **American Samoa's atolls** carry their own names, each in its source's language: Rose Atoll `Motu O Manu` in
  Samoan, Swains Island `Olohega` in Tokelauan (ruled 2026-12-29 and 2026-12-30 by Jens Nordmark (@nordmarj)).

<a id="qualifiers"></a>
### Qualifiers

Settled 2026-09-07. A qualifier is derived, not typed. Native fields carry none typed: the six typed into `placeOri` (US-FL, US-GA, BR-AM, VE-L, VE-T, VE-Z) were
stripped (ruled 2026-11-29 by Jens Nordmark (@nordmarj)).

- **Where two answers collide, a qualifier separates them**:

  | collision | separated by | example |
  |---|---|---|
  | a unit and its own capital | the type | `Kagoshima (prefecture)` |
  | two units of one country | the type | `Minsk (city)` / `Minsk (region)` |
  | units in different countries | the country | `La Rioja (Spain)` |
  | both | both | `La Rioja (province, Argentina)` |
  | two second-level units of one country and one type | the type and the first-level unit | `Suzhou (prefecture-level city, Jiangsu)` (ruled 2026-12-24 by Jens Nordmark (@nordmarj)) |

- **A qualifier names the parent in full** (`La Rioja (Argentina)`), never by a code.
- **A qualifier in a native field is localised.** It is the country card's own `placeOri`, in the row's
  language: `Limburg (Nederland)`, `Jura (Suisse)` (2026-09-26).
- **A type is never appended to a name that already carries it, and a country never takes a country
  qualifier.**
- **A trailing qualifier such as `Georgia (country)` is part of the answer.**
- What each type's qualifier says is set in `types.tsv`. Mexico City's qualifier is `district` (ruled
  2026-09-20 by Jens Nordmark (@nordmarj)). A Chinese prefecture-level city keeps its whole type,
  `Shijiazhuang (prefecture-level city)`, since `city` would not tell it from its seat (ruled 2026-12-23 by Jens
  Nordmark (@nordmarj)). A qualifier that vanishes leaves a card with no unique answer.
- <a id="abkhazia-ruling"></a>**The Abkhazia ruling** (2026-11-22, by Jens Nordmark (@nordmarj)). A de facto
  state's country card that shares its name with a card of the state claiming it takes a type qualifier, as
  `Georgia (country)` does: `self-declared state` has the qualifier `state` in `types.tsv`, so Abkhazia's card
  answers `Abkhazia (state)` and Georgia's autonomous republic `Abkhazia (Georgia)`. The other self-declared
  states share no name with another card and take none.
- **A capital takes no country qualifier**: see [the capital-qualifier rule](#capital-qualifier-rule)
  (2026-11-22).

---

<a id="languages"></a>
## 6. Languages

<a id="language-field"></a>
### `language`: the language of the native names

`language` names **the languages that `placeOri` and `capitalOri` are written in**, in the same order,
separated by ` / `. It is not the polity's official language. The IPA labels follow it.

<a id="language-name-rule"></a>
#### Language names (the language-name rule)

Ruled 2026-11-22 by Jens Nordmark (@nordmarj). **A language is named by its English Wikipedia article title,
without the word "language" or a disambiguator**, in `language`, `otherLanguages` and the IPA labels alike. Where
the name in use is a redirect, the article it leads to gives the name: `Boro`, not `Bodo` (`Bodo language` leads
to `Boro language (India)`). A language is named once on a card, never under two names. Examples: `Guarani`, not `Guaraní`; `Sotho`, not
`Sesotho`; `Tswana`, not `Setswana`; `Northern Sotho`, not `Pedi` or `Sepedi`; `Northern Sámi`, not `Northern
Sami`; `Mandarin Chinese`, not `Mandarin`; `Chewa`, not `Chichewa` or `Nyanja`; `Sinhala`, not `Sinhalese`;
`Maldivian`, not `Dhivehi`; `Tetun`, not `Tetum`; `Kiribati`, not `Gilbertese`.

<a id="region-language-rule"></a>
#### A region with a language of its own

Ruled 2026-09-26 by Jens Nordmark (@nordmarj). Cells also call this *the region-language rule*, *the
at-most-two rule* and *the own-language-first rule*.

- The native names are written in **the region's official languages other than English, at most two**:
  `Catalunya / Cataluña`.
- **The region's own language comes first**, meaning the one that is official in the region but not
  nationwide. Where neither language is the region's own, the order is the one its statute gives; where the
  statute gives none, the more spoken language comes first.
- **Where English is the national language, the region's own language stands alone**: `Cymru`, `Hawaiʻi`,
  `தமிழ்நாடு`.
- **A name spelled alike in both languages is written once**: `Galicia`, `Barcelona`.
- **A third official language, and any language that is recognised but not official, goes to
  `otherLanguages`.**

<a id="english-rule"></a>
#### English in `language` (the English rule)

Ruled 2026-10-01 by Jens Nordmark (@nordmarj). **`language` always names English where English is an official
or main language of the place.** The native name itself stays non-English.

- English comes **first where it is the main language**: Ireland `English / Irish` with `Éire`; Canada `English
  / French`; the Isle of Man `English / Manx`.
- **Otherwise English comes after the native name's languages**: Kenya `Swahili / English`.
- English is then never listed in `otherLanguages`.
- Gibraltar's `language` is English alone; Spanish and Llanito go in `otherLanguages` (ruled 2026-09-30 by Jens
  Nordmark (@nordmarj)).

<a id="country-card-rule"></a>
#### A country card (the country-card rule)

Ruled 2026-10-01 by Jens Nordmark (@nordmarj). A country card takes **its official languages other than
English, at most two**. They are in the constitution's order, or failing that the more spoken first:
Tajikistan `Тоҷикистон / Таджикистан`, `Tajik / Russian`.

<a id="nationwide-rule"></a>
#### Official across the country, official in each region (the nationwide rule)

Ruled 2026-10-01 by Jens Nordmark (@nordmarj). Cells also call this *the national rule*.

- **A language official across the whole country is official in each of its regions.**
- **Where the region's own law names its official languages, that law decides.** Examples: a Swiss canton's
  constitution, a Belgian language area, a Canadian province, an Ethiopian region.
- **A language official in only part of a region is not official in it.** Italian and Hungarian, official in a
  few Slovenian municipalities, are not official in Slovenia's statistical regions.
- **Sámi in Norway** (ruled 2026-10-02 by Jens Nordmark (@nordmarj)) is shown only on the counties whose
  official name has a Sámi form by law. The country card and the other counties are Norwegian; Sámi goes in
  the country card's `otherLanguages`.

<a id="several-languages-rule"></a>
#### A region with several languages of its own

Ruled 2026-09-30 by Jens Nordmark (@nordmarj).

- **Keep the national language as one of the two, and add the region's most-spoken language of its own.** The
  rest go in `otherLanguages`.
- Where two of the region's own languages spell the name alike, it is written once. `language` then names both,
  in order of speakers, and one IPA half is labelled with each (`Erzya / Moksha : [...]`).

<a id="skip-when-unsure"></a>
#### Skip a second language where unsure

Ruled 2026-10-01 by Jens Nordmark (@nordmarj). A language joins `language` and `placeOri` only where a stored
source shows it is official in the region. Otherwise the national language stands alone (Panama's comarcas).

<a id="working-language-ruling"></a>
#### Working languages (the working-language ruling)

Ruled 2026-10-03 by Jens Nordmark (@nordmarj).

- **A language that the constitution or a law names as a working language counts as official.** Examples:
  French in Mali, Burkina Faso and Niger; Tigrinya, Arabic and English in Eritrea.
- A lingua franca that no law names does not count.
- A region's names stay in French with the type word (`Région de Kayes`). A national language joins only where
  a stored source gives the name in it; in Niger, Hausa then comes first.
- **English joins `language` where the charter names it a working language too** (Burkina Faso, Niger).
- **Mauritius** (ruled 2026-10-04 by Jens Nordmark (@nordmarj)): section 49 of its constitution is read under
  this ruling, so the cards take French and English. Creole comes first in `otherLanguages`.
- **Ethiopia goes by its constitution only.** Amharic is the federal language, and each region takes its own
  constitution's languages. A government announcement is not a law.

<a id="country-language-rulings"></a>
#### Rulings on languages by country

- **An Indian state is bilingual in the order of its own official-language law** (ruled 2026-10-04 by Jens
  Nordmark (@nordmarj)). The principal language comes first. An additional official language follows where a
  stored source gives the name in it (`Telugu / Urdu`); where many are official, the most spoken one follows.
- <a id="indian-english-ruling"></a>**The Indian English ruling** (2026-11-22, by Jens Nordmark (@nordmarj)).
  Where a stored source makes English official in an Indian state or territory by its own law, `language` names
  English after the native names' languages, as [the English rule](#english-rule) has it, and English leaves
  `otherLanguages`. Where no stored source says so, English stays where the card has it. It applies to
  Puducherry `Tamil / English`, Haryana `Hindi / Punjabi / English`, Ladakh `Hindi / English`, Delhi
  `Hindi / Punjabi / English` (the Delhi Official Languages Act 2000) and Goa `Konkani / Marathi / English` (the
  Goa, Daman and Diu Official Language Act, 1987).
- **A constitution's alphabetical list of languages sets no order** (ruled 2026-10-03 by Jens Nordmark
  (@nordmarj)). Bolivia's departments take Spanish and their own language, the more spoken first: Potosí
  `Quechua / Spanish`.
- <a id="albanian-first-ruling"></a>**The Albanian-first ruling** (2026-10-13; extended 2026-10-20 and 2026-10-28,
  by Jens Nordmark (@nordmarj)). In North Macedonia, Albanian goes first in `language` wherever it is the
  largest mother tongue, and a plurality is enough. The municipalities' other languages are read from the 2021
  census's mother-tongue figures, with a 5% bar. The country card is `Macedonian / Albanian`.
- **North Macedonia's co-official languages** (ruled 2026-12-28 by Jens Nordmark (@nordmarj)). A mother tongue of 20%
  or more is official in its municipality by law, and joins `language`, `placeOri` and `capitalOri` where a source
  gives the name in it. Macedonian comes first unless the other language is the largest. Without a sourced name it
  goes to `otherLanguages`.
- **Kazakhstan's region capitals are written in Kazakh and Russian**, as their `placeOri` is (ruled 2026-10-28
  by Jens Nordmark (@nordmarj)).
- **Jersey follows the Guernsey pattern**: `English / Jèrriais`, with French in `otherLanguages`.

<a id="other-languages"></a>
### `otherLanguages` (the otherLanguages rule)

Ruled 2026-09-26 by Jens Nordmark (@nordmarj); narrowed 2026-10-01.

- **What it holds**: the region's official or major languages **other than the ones `language` names**, in
  English, separated by ` / `.
- **Order**: official languages first, then other major ones; within each group, by number of speakers.
- **Length**: name four, then `and N more`.
- <a id="what-counts"></a>**What counts as a language here.** A stored source must say one of the following
  about that language in that region:
  - **The language is official there.** On a country card, a language counts as official if it is recognised
    nationally and official in one of the subdivisions (Ethiopia's Afar), or if the state recognises it as a
    national language by law or decree (<a id="national-recognition-rule"></a>the national-recognition rule,
    2026-10-01).
  - **At least 5% of the region's people speak it natively.** The figure must be for the region, not the
    country. An ethnicity share does not count, and neither does second-language knowledge.
    - <a id="everyday-language-rule"></a>**The everyday-language rule** (2026-10-01): where the census asks
      only for the everyday or main language, that figure counts (Burgenland Croatian at 6.1%).
    - **A figure from before 2000 does not count** (ruled 2026-10-02 by Jens Nordmark (@nordmarj)).
    - A figure that a dated source cites counts as of that source's date.
  - **The region's official name is in that language.**
- **Exceptions ruled by country** (each by Jens Nordmark (@nordmarj)):
  - **Mali's regions show `-`** (2026-10-13). No regional speaker figures exist for the 13 national languages
    that the 2023 constitution makes official.
  - **Burkina Faso's regions show `-`** until the law listing its national languages is stored (2026-10-20).
    Its card takes Fula and Gourmanché by the 2006 census's native-speaker figures (2026-12-17).
  - Ghana's eleven government-sponsored languages do not count, because no law names them (2026-10-13).
- <a id="recognition-rulings"></a>**What counts as official, and as a figure** (each ruled 2026-12-17 by Jens
  Nordmark (@nordmarj)):
  - **Official for some functions counts.** French in Manitoba, Ontario and Alberta (the legislature, the
    courts, services) and Lebanon's French count, as Jersey's French does.
  - **A recognition below the state counts.** A regional or local body's own act giving a language status
    qualifies it there: a resolution (Martinique's Creole), a council's recognition (Catalan in
    Pyrénées-Orientales), a recognising act (Nova Scotia's Mi'kmaq), an ordinance (La Union's Ilocano), a statute
    naming a local language for public use (the Matsu dialect).
  - **A national act giving a language status in a named region counts there**, like a regional act: a European
    Charter ratification's declaration naming a Land or region, or a federal law naming a region's language.
  - **The status must cover the whole region.** A language official or recognised in only some of a region's
    municipalities is not official in it (Sweden's administrative areas, Poland's auxiliary languages, the East
    Cantons' German in Wallonia).
  - **A province's official languages carry to its districts** where the province uses them throughout
    (Vojvodina's districts).
  - **A policy document is not a law** (Nigeria's French, named in its National Policy on Education).
  - **A law that only protects or promotes a language counts, for now** (ruled 2026-12-28 by Jens Nordmark
    (@nordmarj)): 12 cards in Spain, 8 in Italy and Jeju rest on such a law, and Campania takes Neapolitan.
    Provisional.
  - **A national recognition stays on the country card.** Only official status carries to the regions; a
    language a national law recognises without making it official (Panama's indigenous languages, Spain's and
    Brazil's sign languages) is shown on the country card alone.
  - **A recognition counts only for the languages it names.** An act that admits "Indigenous languages" without
    naming any adds nothing (Yukon).
  - **A national recognition counts only once its law or decree is stored.** Nigeria's French, Salvadoran Sign
    Language and Northern Ireland's sign languages wait for the text of the instrument.
  - **A scholarly atlas counts as a figure for the region.** One author's estimate does not, nor a count that
    spans several regions. Varieties of Chinese with their own English Wikipedia article count as languages.
  - **An undated or weakly sourced figure does not count**: an uncited table, an undated figure, a tourism or
    hobby site.
  - **A statement that (nearly) all the people speak a language natively stands in for the figure** (Cape
    Verdean Creole, Nui's Gilbertese). "Predominant" does not.
  - **Where no census ranks the official languages, the legal order stands** (Amapá, Zimbabwe).
  - **A census share of languages used, where several could be named, is not a native figure** (Morocco, 2014).
- **A second-level card's `otherLanguages` follows its first-level card's** in Nepal, Italy, China, South Africa and
  Peru (ruled between 2026-12-14 and 2026-12-29 by Jens Nordmark (@nordmarj)). A language that has a status in the
  unit itself is added, and one that the card's `language` names is left out.

<a id="none-found-convention"></a>
### The none-found convention

Ruled 2026-09-30 by Jens Nordmark (@nordmarj) for `currency`, `callingCode` and `ccTld`, and 2026-10-01 for
`otherLanguages`.

- **The rule:** where the sources a reader checked hold nothing that qualifies, the empty cell gets `-`, the
  deliberate blank. Its `#why` names the pages read.
- **On `currency`, `callingCode` and `ccTld`, `-` means the unit has no value of its own.** No registry says
  that a unit has *no* currency or code, so the registry page read is cited without a quote.
- **On `otherLanguages`, `-` means no language met the bar in the stored sources.** It does not mean the
  region has no other language.
- **A none-found never overwrites a value.** On a filled cell, it becomes a question.

---

<a id="category-and-status"></a>
## 7. Category and status

<a id="specific-term-rule"></a>
### The category is the specific term (the specific-term rule, the 2026-09-18 ruling)

Ruled 2026-09-18 by Jens Nordmark (@nordmarj).

- **`category` is the most specific type English uses for the unit**: its statutory or status-bearing phrase.
  It is not the head noun the unit shares with its siblings. Examples: `economic prefecture`, `self-governing
  city`, `metropolitan province`, `autonomous province`, `centrally-governed city`.
- **A register or Wikidata value that flattens a country's types into one word does not override it.**
- **Counting sources does not settle it.** What decides is whether English uses the specific phrase for this
  unit.
- **A category is a type, never the unit's own name.** Nigeria's `Federal Capital Territory` is a `capital
  territory`.
- <a id="local-form-ruling"></a>**The local-form preference.** A local type word is used where English has
  adopted it for that country: Ukraine's `raion`, Russia's `oblast`, France's overseas `commune` (*the
  French-administration convention*). Otherwise the English word is used.
  - <a id="rayon-ruling"></a>**The rayon ruling** (2026-09-18) is an example: English titles every Azerbaijani
    unit `… District`, so the category is `district`.
- **A sub-provincial city of China is a `prefecture-level city`**, as the other cities of its tier; the rank above it
  is left out (ruled 2026-12-28 by Jens Nordmark (@nordmarj)).
- **Rose Atoll and Swains Island are each an `atoll`**, not a `district` of American Samoa (ruled 2026-12-29 by Jens
  Nordmark (@nordmarj)).
- **A specific category is corrected only on evidence that it is wrong** (ruled 2026-09-30 by Jens Nordmark
  (@nordmarj)): the term is not current, not used in English, or names a different tier. Where unsure, a
  question is raised.

<a id="cook-islands-ruling"></a>
### A governing body is not a unit type (the Cook Islands ruling)

Ruled 2026-09-18 by Jens Nordmark (@nordmarj). A term that names a council (`island council`, `town council`)
names the body, not the place it governs. The exception is where English names the unit by its council. The test
is whether English uses the word for the place. Trinidad and Tobago's regions are therefore `region`, not `regional
corporation`: the corporation governs the region (ruled 2026-12-28 by Jens Nordmark (@nordmarj)).

<a id="rule-7"></a>
### A city that is its own first-level unit

Ruled 2026-09-30 by Jens Nordmark (@nordmarj). Such a city takes **the type its law gives it, where English uses
that type**. Otherwise it is a `city`. It never takes its own name as its type.

<a id="status"></a>
### Status

- **`status` is the political status as a phrase**: `sovereign state`, `oblast of Russia`, `unincorporated
  territory of the United States`.
- <a id="sevastopol-ruling"></a>**A status asserts the sovereignty the card is drawn under** (ruled 2026-09-18
  by Jens Nordmark (@nordmarj); *the Sevastopol ruling*). A region drawn under a country names that country:
  `UA-40` is a `city in Ukraine`. The de facto position goes in `note`.
- **A first-level status is composed from its `category`** (ruled 2026-09-18 by Jens Nordmark (@nordmarj)). To
  correct it, correct the category or the country card's `placeEng`. A term that already uses its *of* is
  joined with *in*.
- <a id="polity-type-rule"></a>**A country card's `category` is its polity type** (*the polity-type rule*, also
  *the level-0 category rule*): the status phrase without the sovereign's name (ruled
  2026-09-20 by Jens Nordmark (@nordmarj)). The overlap between the two fields is accepted.
- **A status names the parent state wherever one exists**: `Crown Dependency of the British Crown` (ruled
  2026-09-20 by Jens Nordmark (@nordmarj)). England's ceremonial counties name England: `ceremonial county of England`
  (ruled 2026-12-29 by Jens Nordmark (@nordmarj)). The council areas of Scotland, the counties and county boroughs of Wales
  and the districts of Northern Ireland name their nation in the same way: `council area of Scotland` (ruled 2026-12-31 by
  Jens Nordmark (@nordmarj)).
- Where no sovereign is asserted, `status` repeats the category: Western Sahara is a `disputed territory`;
  Somaliland and Northern Cyprus are `self-declared state`s; Bir Tawil is an `unclaimed territory` (ruled
  2026-09-20 by Jens Nordmark (@nordmarj)).
- <a id="siachen-ruling"></a>**The Siachen ruling** (2026-11-22, by Jens Nordmark (@nordmarj)). The Siachen
  Glacier's card asserts no sovereign: Natural Earth files it under a `Kashmir` that is no card, so its `admin`
  is empty, as Palestine's is, and its `status` repeats its category, `disputed territory`. India's holding
  and Pakistan's claim are in `note`.

---

<a id="capitals"></a>
## 8. Capitals

<a id="capital-conventions"></a>
### What a capital is (the capital conventions)

Ruled 2026-09-15, with the later rulings marked.

- <a id="station-rule"></a>**The station rule.** An uninhabited island or territory has no capital, **unless
  one research station or base is there**, which is then the capital. Examples: Port-aux-Français, Olonkinbyen,
  Willis Island, Sand Island (Midway), King Edward Point, Diego Garcia. Several competing stations make no
  capital (Antarctica).
- **A territory run from outside, with no seat of its own, has none** (Tuamotu-Gambier). Tajikistan's Districts
  under Central Government Jurisdiction, run from Dushanbe, which lies outside them, have none (ruled
  2026-10-01 by Jens Nordmark (@nordmarj)).
- <a id="no-named-seat"></a>**The no-named-seat ruling.** A parish or similar local unit whose sources name no
  seat has none. A dataset's silence is not absence; a source saying that no seat is named is.
- <a id="village-name-rule"></a>**The village-name rule.** A unit named after a village takes that village
  (Anguilla's districts).
- **A municipality administered directly by the state has itself as its capital** (Beijing, not Tongzhou). A
  city-state's capital is itself. So is a Chinese prefecture-level city's, never a district within it; an autonomous
  prefecture, a prefecture or a league takes its seat, read from a source (ruled 2026-12-23 and 2026-12-24 by Jens
  Nordmark (@nordmarj)).
- **Western Sahara: Laayoune. The West Bank: Ramallah.**
- **A seat that is a town inside a municipality of another name is the town**, the municipality named in `note`:
  Martadi, Taulihawa (ruled 2026-12-15 and 2026-12-30 by Jens Nordmark (@nordmarj)).
- Saipan's capital is San Jose, the village of its Mayor's Office, not Capitol Hill, the Commonwealth's seat;
  `capitalOri` has the office's own name for it, `Oleai` (ruled 2026-12-28 by Jens Nordmark (@nordmarj)).
- England's ceremonial counties have no capital. The note names the county town where a source does (ruled 2026-12-29
  by Jens Nordmark (@nordmarj)).
- <a id="no-seat-in-law"></a>**No seat in law, no capital** (ruled 2026-10-01 and 2026-10-13 by Jens Nordmark
  (@nordmarj); also called *the Iceland ruling*). Where no settlement holds a seat in law and the unit has no
  office of its own, the capital is `-`. Examples: Iceland's eight regions, Antigua's parishes.
  - A Jersey parish takes its own name, the address of its Parish Hall.
  - A Guernsey parish takes its own name, the locality of its Douzaine's office (ruled 2026-10-18 by Jens
    Nordmark (@nordmarj); this overturned the `-` of 2026-09-15).
- <a id="seat-rule"></a>**The seat rule (the working-seat rule)** (ruled 2026-10-04 by Jens Nordmark
  (@nordmarj)). Where the seat in law and the working seat differ:
  1. the capital is **where the unit's own government actually sits, if that is inside the unit**;
  2. otherwise it is the seat in law;
  3. with no seat in law, it is `-`.

  The other seat goes in `note`. Three city halls make a split capital (`Gwangju / Muan / Suncheon`).
  **Jerusalem Governorate** is the exception: its capital is Jerusalem, the official seat, though its offices
  sit in al-Ram (ruled 2026-11-16 by Jens Nordmark (@nordmarj)).
- **Where a government sits in two places and no law names a seat**, the capital is the city the sources name, with
  the Governor's office, and `note` names the other place: Kandy (Pallekele), Jaffna (Kaithady) (ruled 2026-12-29 by
  Jens Nordmark (@nordmarj)).
- **A split capital lists every city**, ` / `-separated, in `capitalEng`, `capitalOri` and `capitalCoord`, on every
  card that has one: Sri Lanka `Sri Jayawardenepura Kotte / Colombo`, Eswatini `Mbabane / Lobamba` (ruled 2026-12-28
  by Jens Nordmark (@nordmarj)).

<a id="capital-names"></a>
### The capital's names

- **`capitalEng` is the capital's English Wikipedia article title**, with any disambiguator dropped (ruled
  2026-10-13 by Jens Nordmark (@nordmarj)): `Fort-Dauphin`, `Port Blair`.
- <a id="capital-qualifier-rule"></a>**A capital carries no country qualifier (the capital-qualifier rule)**
  (ruled 2026-11-22 by Jens Nordmark (@nordmarj)). `capitalEng` and `capitalOri` hold the city's name alone:
  `Victoria`, not `Victoria (Canada)`; `La Paz / Chuqiyapu`. Capitals that share a name are told apart on the
  card instead: the `capital -> place` front's caption names every other card of the same level whose capital
  shares the city's name, whatever its country (British Columbia's names Labuan).
- <a id="city-government-form-rule"></a>**`capitalOri` is the official native name that the city's own
  government uses** (ruled 2026-09-30 and narrowed 2026-10-01 by Jens Nordmark (@nordmarj)). Cells also call
  this *the capitalOri rule* and *the official-name rule*.
  - Examples: `مدينة الكويت`, `Ciudad de México`, but `Buenos Aires`. A long ceremonial or statutory form is
    left out.
  - **Where no stored source shows the city government's own form, the question stays open** (ruled 2026-10-13
    by Jens Nordmark (@nordmarj)).
  - **The native-language Wikipedia's form stands where no city-government page is reachable** (ruled
    2026-10-19 by Jens Nordmark (@nordmarj)).
- <a id="dzongkhag-town-ruling"></a>**The dzongkhag-town ruling** (2026-10-19, by Jens Nordmark (@nordmarj)). A
  Bhutanese town that is named after its dzongkhag and run by the dzongkhag administration takes the
  dzongkhag's name without `རྫོང་ཁག`; Dagana takes the official `དར་དཀར་ན་`. This is an exception to the
  city-government-form rule. A town with a government of its own (a thromde) is not covered.
- **Algeria's `capitalOri` takes what the sources give** (2026-09-15). It is Arabic only where no source names
  the town in Tamazight, and a half is never copied from the province's name. Overture's Tamazight name is taken where
  its spelling agrees with the province's; where it differs, only on a second source (ruled 2026-12-28 by Jens Nordmark
  (@nordmarj)).

<a id="capital-sources"></a>
### Choosing a capital from the sources

- **No source is an authority.** Natural Earth's points are matched by position, never by name; Wikidata's
  capital by code; Overture's capital division never by name.
- **A capital is filled where at least two of the three sources agree, and no source that answers names another
  city.** A disagreement becomes a question.
- **`-` is written only where a source says there is none.** Silence is missing data.
- <a id="twin-town-exception"></a>**A Natural Earth place within 5 km of Overture's capital names Overture's
  place, except twin towns** (2026-09-14; *the twin-town exception*). A pair of towns that are separate places is
  named row by row in `card_rulings.tsv` (Nazareth and Nof HaGalil, San Juan and Cataño).
- <a id="lagging-sources"></a>**Sources that lag together are no evidence** (2026-09-14). Where the sources agree
  on the capital of a unit merged since they were made, the agreement may only show the old capital, so the
  capital is withheld until read against the law that merged it (Vietnam's 22 merged provinces).

<a id="r1"></a>
### The capital's coordinate: rule R1

Ruled 2026-10-19 by Jens Nordmark (@nordmarj). `capital_points.tsv` holds R1's choice for each city.
`capitalCoord` in `regions.tsv` holds the decided value, as `lat, lon` to six decimals.

- **Only a point that names the capital counts.** Its name folds to the city's name, or is a near-spelling of
  it, or the point lies within 5 km of a point that does. Two sources agreeing on another place never count.
- **With three sources, a point more than 10 km from both of the others is dropped.**
- **Order of preference**:
  1. GeoNames (populated places only)
  2. Overture
  3. PCGN, the UK's Permanent Committee on Geographical Names, whose factfile centres are the fifth opinion
     (ruled 2026-10-21 by Jens Nordmark (@nordmarj))
  4. English Wikipedia
  5. Natural Earth

  A point inside the card's region is preferred.
- **When a question is raised**:
  - the chosen point is more than 10 km from another counting source;
  - a lone point lies more than 2 km outside its region;
  - every point names another place.
- **A point outside its region that two sources agree on stands.**
- **A Chinese prefecture-level city's point is the city's own place**, not its seat district's. Where two points of
  the city disagree, the one in the seat of the city government stands (Nanping's in Yanping; ruled 2026-12-24 by
  Jens Nordmark (@nordmarj)).
- **Two cards with the same capital share one point where it lies inside both**: the one the order above puts
  first (ruled 2026-12-21 by Jens Nordmark (@nordmarj); Labasa on Macuata and the Northern Division).
- **A capital that no source reaches through a join is placed by hand from the GeoNames dump** (ruled 2026-12-19 by
  Jens Nordmark (@nordmarj); Navua), and so is one whose GeoNames point the join missed (ruled 2026-12-25; George and
  Hung Hom).
- **Where GeoNames lies about 5 km or more from two other sources that agree, Overture's point is written by hand**
  (ruled 2026-12-29 by Jens Nordmark (@nordmarj); Nyamata).
- <a id="satellite-points"></a>**A satellite picture may settle which source's point stands in the town** (ruled
  2026-12-29 by Jens Nordmark (@nordmarj)). It chooses between points that sources give and never makes one, for it
  shows a town and not its name. The row's `#why` names the picture (Copernicus Sentinel-2, 10 m), its date and
  address, and what is seen at each point.
- **A question is answered by writing the `capitalCoord` cell.** A row whose `#why` names a person is never
  overwritten.
- A capital point is joined to its source by exact title or id, never by a search. A disambiguation page, or a
  page that is not a settlement, gives no point.

---

<a id="ipa"></a>
## 9. Pronunciation (IPA)

<a id="ipa-convention"></a>
### The IPA convention

Ruled 2026-09-15.

- **`placeIPA` and `capitalIPA` give the pronunciation of the native name the card shows**, in the source's
  delimiters.
- **They come only from a source**, except where the rules below allow a derived or joined IPA.
- **A bilingual name's halves are labelled**: `Sinhalese : [...] - Tamil : [...]`. A one-language IPA takes
  no label.
- <a id="same-name-rule"></a>**The same-name rule.** A region and its capital, or a country, that share the
  identical native name share its pronunciation.
- <a id="longer-form-rule"></a>**The longer-form rule.** Where the source transcribes a longer form, the
  matching words stand. A type word or augment that the card drops is left out of the IPA (Serbian `округ`,
  Kinyarwanda `u Rwanda`).
- **A type word the card keeps need not be pronounced** (Greenland's `Kommunia` cards, Hsinchu's `市`).
- <a id="sole-dialect-form"></a>**The sole-dialect-form convention** (*the dialect rule*). A dialect
  pronunciation of the same name is accepted where it is the only one. A different variety with its own
  standard is not a dialect spelling: the Cantonese or Wu offered for Chinese cards gave way to Mandarin.
- <a id="typo-rule"></a>**The typo rule.** An obvious typo in a source's IPA is fixed and noted. A doubtful
  one is not.
- **A pronunciation that the source generates from a template is the source's IPA**, as rendered.
- **French IPA stands for a Seychellois Creole name**, labelled `French`.
- <a id="another-language-rule"></a>**IPA in another language of the place stands where the card's language
  has none**, labelled with that language (*the another-language rule*). Since 2026-10-18 this needs a stored
  source saying the language is spoken in the region ([the IPA conventions of 2026-10-18](#ipa-2026-10-18)).
- <a id="nDjamena-convention"></a>**The N'Djamena convention** (2026-09-26) is an example: French IPA of the
  same spelling stands for an Arabic-script name, labelled `French`.
- **geosiwk is a source where no other is.** A stored source replaces a geosiwk value. A geosiwk value that is
  itself defective is a question.

<a id="whole-name-rule"></a>
### The whole-name rule

Ruled 2026-09-26 by Jens Nordmark (@nordmarj).

- **An IPA must cover the whole name the card shows.** A partial one is `none-found`.
- <a id="bilingual-rule"></a>**The bilingual rule** (ruled 2026-09-30 by Jens Nordmark (@nordmarj)). Where only
  one half of a bilingual name has a sourced IPA, that half stands, labelled, and the other half is left out.
  The whole-name rule applies within each half. The label is the language the source gives (`Macedonian :
  [ˈtɛtɔvɔ]` for `Tetovë / Тетово`). Several capitals in one cell, and one name in two scripts, take no label (ruled
  2026-12-25 by Jens Nordmark (@nordmarj)).
- <a id="same-capital-ipa"></a>**Two cards with the same capital carry the same IPA, the sourced one** (ruled 2026-12-19
  by Jens Nordmark (@nordmarj)). A card's own language comes first: the City of Tshwane, a card in English, gives
  Pretoria's English IPA, where South Africa's gives the Afrikaans one (ruled 2026-12-25 by Jens Nordmark (@nordmarj)).
- **Where the source gives two variants, both may stand** (ruled 2026-12-25 by Jens Nordmark (@nordmarj)). A variant
  that is only a fragment of the name is left out.
- **An unsourced IPA is brought to its source's transcription, however small the difference** (ruled
  2026-09-30 by Jens Nordmark (@nordmarj)).
- **An IPA may be composed by cutting the article or suffix that the card's name drops** from the sourced IPA
  of the full form: `Prizreni` gives Prizren (ruled 2026-10-13 by Jens Nordmark (@nordmarj)).
- Mali's IPA tagged `und` (undetermined language) stands where it matches the card's name (2026-09-26).

<a id="haiti-ruling"></a>
### The Haiti ruling

Ruled 2026-09-30 by Jens Nordmark (@nordmarj). On Haitian cards, French IPA stands only where it plainly
transcribes the Creole name the card shows. Where the names differ (`Nòdès` / Nord-Est) and the fit is unsure,
the cell is cleared.

<a id="saba-ruling"></a>
### The Saba ruling

Ruled 2026-10-02 by Jens Nordmark (@nordmarj); bounded 2026-11-17.

- **A native name spelled as in English takes only its native IPA.** Saba's `Saba` and Sint Eustatius's
  `Oranjestad` are Dutch names: their IPA is the Dutch one alone, unlabelled. An English half is dropped, even
  where `language` names English.
- **Where the name only looks English, no English IPA is used** (Saint Martin in Guernsey; Rabat in Malta).
  Where the native name *is* the English word, see [the English-IPA convention of 2026-10-18](#ipa-8).

<a id="joined-ipa"></a>
### Joined and derived IPA

Ruled 2026-10-18 by Jens Nordmark (@nordmarj).

- **Joined word by word.** Where no source pronounces the whole name, its IPA may be joined from the sourced
  IPAs of each word, all in the card's language: Iran's `استان X`, Anguilla's `George Hill`. Every source is
  cited, and `#why` says it is a join.
- **The genitive derivation.** A Latvian `X novads` card, whose name stands in the genitive (`X novada`), may
  take the genitive derived from the nominative's sourced IPA. Since 2026-10-18 this covers Lithuanian too
  ([the IPA conventions of 2026-10-18](#ipa-2026-10-18)).
- <a id="same-spelling-ruling"></a>**The same-spelling ruling** (2026-10-18). A Wiktionary entry for *another
  place* with the identical spelling may supply the IPA, if it is in the card language's own section (Maryland
  for Liberia's county, Boa Vista).
  - **Never a homograph exonym** (ruled 2026-10-19 by Jens Nordmark (@nordmarj)): `Canaries` is not the Canary
    Islands.
  - **Never a line the source itself doubts** (2026-10-19): "Can we verify this pronunciation?".

<a id="ipa-2026-10-18"></a>
### The IPA conventions of 2026-10-18

Ruled 2026-10-18 by Jens Nordmark (@nordmarj). Cells cite them by their content and date ("phonemic over
narrow, an IPA convention of 2026-10-18"); the numbers are the order they were ruled in.

| no. | rule |
|---|---|
| 3 | French Wiktionary's `\mun.du\` is written `[mun.du]` |
| <a id="ipa-4"></a>4 | **Phonemic over narrow**: where an entry gives a phonemic `/…/` and a narrow `[…]`, the phonemic is written |
| 17 | the same applies where the phonemic form is on a separate line |
| 7 | **"Another language of the place"** counts only where a stored source says the language is spoken in the region (not Yoruba for Imo) |
| <a id="ipa-8"></a>8 | **An English IPA stands, labelled `English : […]`, where a native name spelled as in English has no native IPA**, until a native one is sourced. A line "approximating" the native pronunciation (Taranaki) stands unlabelled. *Bounded 2026-11-17: only where the native name is the English word* ([below](#ipa-2026-11-17)) |
| <a id="ipa-9"></a>9 | **The accent rule (the Commonwealth convention)**: where an entry lists several accents, a Commonwealth English card takes Received Pronunciation, or a line naming the card's own country. Liberia takes the US line. Portuguese-speaking Africa takes "(Portugal)". French in Canada takes the Canadian line (2026-12-25). Spanish takes the general line. Arabic and Persian take the standard or formal line. Vietnamese takes Hà Nội. Otherwise the first variant is taken. Chinese tone notation stays as written |
| 11 | an entry defining only a surname, given name or demonym may supply the IPA, if it is in the card's own language section |
| 12 | **a dialect-only line** stands only where the dialect is spoken in the region (Sidon takes the Levantine line) |
| 13 | an obvious typo is fixed and noted (the typo rule) |
| 14 | **a split capital's sourced seat stands alone**, labelled with the city's name (`Dehradun : /…/`) |
| 15 | the genitive derivation covers Latvian and Lithuanian |
| — | **the type word is pronounced only where the name without it is just an adjective** (`Western Province`, Cameroon's `Région du Sud`) |
| — | same-spelling entries count only from the card's own language section |

<a id="english-uk-line"></a>
### English names: the UK line

Ruled 2026-10-20 by Jens Nordmark (@nordmarj). English IPA takes the UK line (Received Pronunciation). The US
line is used only where no UK line exists.

<a id="ipa-2026-11-17"></a>
### The rulings of 2026-11-17

Ruled 2026-11-17 by Jens Nordmark (@nordmarj).

- **A dictionary's single US line counts on any card.** In a word-by-word join it counts word by word, with its
  syllable spaces removed.
- **An English IPA stands where the native name *is* the English word** (Pembroke, Malta: the town's own sense).
  It never stands where the name only looks English ([the Saba ruling](#saba-ruling)). Rotuma takes its
  article's English IPA, which overturns its drop of 2026-10-02.
- **A Xhosa name keeps its Xhosa IPA**, labelled, on a card in Afrikaans and English (Gqeberha). **A half of a bilingual
  name spelled as in English takes the English IPA** where no other is sourced (`ITheku / Durban`) (both ruled
  2026-12-25 by Jens Nordmark (@nordmarj)).
- A rule-derived IPA ignores a Wiktionary entry that was refused as another word.
- **John Rhys's Manx notebooks of 1886-1893, as George Broderick edited them, are a source for Manx names**: the first
  variant that fits the card's spelling, its stress and length marks written ˈ and ː (ruled 2026-12-25 by Jens Nordmark (@nordmarj)).
- `مدينة` before a city's name is a kept type word, as `市` is: Gaza City is `/ɣaz.za/`.
- **A place named by a common word takes that word's IPA** (Vingt-Cinq).
- **A join that mixes `/…/` with `[…]` is written in brackets.** Slashes are used only where every part is in
  slashes.
- **One sound is written one way**, `#why` keeping the source's own form: `w` for a source's `[w̝]` (ruled 2026-12-29
  by Jens Nordmark (@nordmarj)); on the cards of Peru's provinces `tʃ` without a tie bar, and `aj` and `aw` for the
  diphthongs (ruled 2026-12-30 by Jens Nordmark (@nordmarj)).
- **A form that Wiktionary marks "orthographical" is not taken** (Kathmandu; ruled 2026-12-29 by Jens Nordmark
  (@nordmarj)).

<a id="ipa-by-rule"></a>
### IPA derived by rule

Adopted 2026-10-19 by Jens Nordmark (@nordmarj). This overturns "only from a source" for these languages alone.

- **Where no source pronounces the name, the IPA may be derived from the spelling for four languages**, whose
  rules matched the sourced IPA closely when measured against it:
  - Spanish: *distinción* in Spain and Equatorial Guinea, *seseo* elsewhere; Mesoamerican `x` and spellings
    that are not Spanish are refused.
  - Macedonian.
  - Azerbaijani.
  - Tanzanian Swahili. Kenya and Uganda are refused.
- The result is phonemic, in slashes, and leaves out the type word the card keeps. Its `#why` says "derived by
  rule", with the language's measured rate.
- **A sourced IPA always replaces a derived one.**
- **Every other language was measured and refused.** Their spelling does not show stress, length, vowel quality
  or vowels. Epitran is adopted for no language, because it gives no stress.
- <a id="vocalised-ipa"></a>**Arabic-script names from a sourced vocalisation** (ruled 2026-10-20, adopted
  2026-10-21 by Jens Nordmark (@nordmarj)).
  - **The route:** an Arabic-script name may take IPA derived from the BGN/PCGN romanisation printed beside it in
    the PCGN Toponymic Factfiles. The target is Standard Arabic.
  - **Adopted below the usual bar.** The rule matched 88% of the sourced Standard-Arabic names exactly, under
    the usual 93%.
  - **Algeria is left out** (ruled 2026-10-22 by Jens Nordmark (@nordmarj)): only 11 sourced names exist to
    measure against.
  - **The Arabic Wikipedia route is not used.** It derives from a fully vowel-marked form on an Arabic Wikipedia
    page, and matched 81%.
- **Tok Pisin and Somali are source-only** (ruled 2026-10-22 by Jens Nordmark (@nordmarj)). No rule measured
  above 79%.

<a id="wikipron-join"></a>
### The confirmed word-by-word join

Ruled 2026-10-20 by Jens Nordmark (@nordmarj). WikiPron's lists are used only to find each word's headword.

- **A join is written only where every word is confirmed**: the stored Wiktionary entry's first line, for the
  card's language and variety, must give the same transcription.
- **The join is refused** for a language written without its vowels, a heteronym, a homograph that differs
  only in capitalisation, and a short list of refused words.
- A type word the card keeps is left out, unless the rest of the name is only an adjective.

---

<a id="audio"></a>
## 10. Audio

<a id="audio-rule"></a>
### Native recordings (the rule of 2026-11-01, the native-recordings rule)

Ruled 2026-11-01 by Jens Nordmark (@nordmarj). `placeAudio` and `capitalAudio` hold one recording per half of the
native name, chosen in `audio.tsv`.

- **Which recordings count**:
  - A recording counts by IPA's rules: it says the native name the card shows, in that half's language. A type
    word the card keeps need not be spoken.
  - **A recording of the same spelling in the same language counts from every source**, whatever it was
    recorded for.
  - **The exception is a script written without its vowels** (Arabic, Persian, Dari, Urdu, Pashto, Hebrew,
    Sindhi, Kurdish, Kashmiri, in an Arabic or Hebrew script). There, only a recording that Wikidata ties to
    the card's own item counts.
  - A French recording is joined whatever the case of its title: `toumodi` says Toumodi (ruled 2026-12-19 by Jens
    Nordmark (@nordmarj)). It is refused where the lower-case word may be another word, as `buta` is.
  - Two cards with the same capital play the same recording (ruled 2026-12-19 by Jens Nordmark (@nordmarj)).
  - Lucien Mahin's `Zgh …` series on Commons says a Standard Moroccan Amazigh half where its Tifinagh is the
    half's spelling, also where a file is tagged Tachelhit or `tmz` as well (ruled 2026-12-21 by Jens Nordmark
    (@nordmarj)). `Zgh adrar ⴰⴷⵔⴰⵔ.ogg` is refused on Algeria's Adrar Province: it is said in Morocco's standard,
    and `adrar` is also the word for a mountain.
  - A Commons title beginning `Yue-` is a Cantonese recording, and Cantonese and Taiwanese Hokkien recordings are
    joined to the halves written in those languages (ruled 2026-12-22 by Jens Nordmark (@nordmarj)). Lingua
    Libre's Afrikaans `welkom` and `springbok`, titled in lower case, were recorded as the words, not shown to name
    the towns: Welkom and Springbok take no recording (ruled the same day).
  - A `Yue-` title that is only a romanised spelling, `Yue-waan1jai2.ogg`, is joined to a Cantonese capital by the
    Jyutping its article gives, read in the Yale spelling the series uses (ruled 2026-12-25 by Jens Nordmark (@nordmarj)).
  - For China's prefecture-level cards (ruled 2026-12-24 by Jens Nordmark (@nordmarj)), `市`, `自治州`, `地区` and
    `盟` need not be spoken, and a city's capital plays the city's own recording. A file that names no language counts
    only where its description says it is Mandarin and it is plainly the place (Guyuan, Luohe). Qingdao takes the native
    speaker's recording over a non-native one. Gannan's capital `合作` refuses a recording of the word "cooperation".
  - The Commons series `ES-pe - <name>` counts for Peru's cards only (ruled 2026-12-29 by Jens Nordmark (@nordmarj)).
- **Refused**: a recording over 10 s, one with no MP3 transcode, and four recordings in the wrong language.
- **Order of choice**:
  1. tied to the item before spelling-only;
  2. exact before less-type-word;
  3. Lingua Libre, then a file Wikidata names, then one a Wiktionary entry names, then a Commons title;
  4. then the filename.

  **The licence never decides.**
- **A row whose `#why` names a person is never overwritten.** A person's `-` says the half has no recording.
- A recording is used only while its spelling is still that half's, so a renamed card loses a stale recording.
- **Where audio plays**: beside the name wherever a card prints it, **never where the name is the answer**
  (ruled 2026-11-01; fronts included since 2026-11-08, by Jens Nordmark (@nordmarj)).
- <a id="audio-more-sources"></a>**More native sources** (ruled 2026-11-08 by Jens Nordmark (@nordmarj)):
  - Commons series with a variety tag (`Pt-pt …`, `Es-mx-…`), joined on exact spelling and language.
  - The half's own-language Wiktionary, counting only a file whose title tags the half's language.

<a id="english-audio-rule"></a>
### English recordings (the rule of 2026-11-07)

Ruled 2026-11-07 by Jens Nordmark (@nordmarj). `placeEngAudio` and `capitalEngAudio` follow `audio_eng.tsv`. The
rules of the native table apply, with these differences:

- **UK first**: exact before less-type-word; then UK, US, another national variety, unspecified; then tied,
  source, filename.
- **An English type word is dropped as a suffix or a prefix** (`County Clare`, `Canton of Jura`), but never so
  that a bare common word is left (`Eastern`).
- **A spelling that differs only by diacritics counts**, ranked below exact (`Bogota` for Bogotá).
- **A lower-case first letter is no match by rule** (`salt`, `same`): only a person's row can take one.
- **Where the native field already plays the same file, or says the same English name in another recording,
  the English field stays empty.** One button, not two.
- An MP3 original counts as its own transcode.
- **A file whose page names another place or word, or leaves open which is meant, is refused**: `En-us-Man` (ruled
  2026-12-19), `En-us-Worcester` for South Africa's Worcester and `En-uk-Aberdeen` for Hong Kong's Aberdeen (ruled
  2026-12-22), and `Munster` for Münster, since it is the Irish province too (ruled 2026-12-31, all by Jens Nordmark
  (@nordmarj)).
- Cornwall, Essex, Merseyside and County Durham play the speaker from southern England, not an American one (ruled
  2026-12-29 by Jens Nordmark (@nordmarj)).
- The Voice of America Pronunciation Guide's public-domain MP3s are a source, each credited to its entry page.

<a id="currency-audio"></a>
### Currency recordings (the rule of 2026-12-06)

Ruled 2026-12-06 by Jens Nordmark (@nordmarj). One field, appended, holds an English recording of each currency in
the `currency` cell, by the English rule above:

- the whole English name where it is recorded (`Swedish krona`), else its unit word, the name less its country
  word (`krona`, `rupee`);
- it plays beside the currency on the back of `place -> currency` only, never in the fold, where Anki's autoplay
  would play it on every back.
- After the first measurement (130 of 155 currencies recorded), ruled the same day:
  - **English Wiktionary's accent label on a file counts as its variety**, as its title or Wikidata does: Lingua
    Libre's Southern England recordings rank as UK.
  - **A recording of another word is not the currency's**, even where a dictionary heads the entry with it:
    Uzbekistan's som (`sum`) and Zimbabwe Gold (`gold`) have none.
  - **One button per recording**: where two currencies of a cell share a file (Venezuela's two bolívars), it plays
    once.
  - **Each button beside its own currency**: the build writes the answer line, the cell's currencies in its order,
    each followed by its recording's button where it has one (`Indian rupee (INR) ▶ / Bhutanese ngultrum (BTN)`);
    the back shows that line, the plain cell where no currency of it is recorded. A button after the whole line
    would sit beside the wrong currency. The cell and the fold are unchanged.

---

<a id="registry-fields"></a>
## 11. Registry fields: ISO codes, currency, calling code, ccTLD

Ruled 2026-09-29 by Jens Nordmark (@nordmarj). One principle covers all of them: **the value an international
registry assigns to the unit itself.**

<a id="iso-fields"></a>
### The four ISO code fields

- **They are generated from the card's code, never typed.** A country card shows ISO 3166-1 alpha-2, alpha-3
  and numeric (three digits, leading zeros kept).
- A subdivision shows its own ISO 3166-2 code. Failing that, it shows the agreed key; a one-source key is
  shown only where a reading confirmed it. Failing that, it shows nothing.
- **A provisional code is not shown.** [Ruled codes](#codes) win.

<a id="currency"></a>
### `currency`

- **The name and code that ISO 4217 List One lists for the entity**, with the name in English: `Swedish krona
  (SEK)` (ruled 2026-09-30 by Jens Nordmark (@nordmarj)).
- <a id="currency-name"></a>**The English name is the currency's English Wikipedia article title**, its country
  adjective included: `Afghan afghani (AFN)`, `Ukrainian hryvnia (UAH)`, `Tongan paʻanga (TOP)`, never List One's
  bare name (ruled 2026-11-29 by Jens Nordmark (@nordmarj)).
- **Two codes of one cell never share a name** (ruled 2026-12-06 by Jens Nordmark (@nordmarj)). Where one article
  covers both, each takes the English Wikipedia redirect title that names it: Venezuela's `Venezuelan sovereign
  bolívar (VES) / Venezuelan digital bolívar (VED)`, both under the article `Venezuelan bolívar`, which List One
  names `Bolívar Soberano` twice.
- **A dependency's own issue counts where List One gives it a code**: `Falkland Islands pound (FKP)`.
- **Where List One gives the local issue no code of its own, the entity's listed currency is written.** The
  Jersey, Guernsey and Manx pounds are written `Pound sterling (GBP)`.
- <a id="several-currencies"></a>**The several-currencies ruling** (2026-09-30, by Jens Nordmark (@nordmarj)).
  Where List One lists several currencies, every one is written, ` / `-separated, in List One's order: Haiti
  `Haitian gourde (HTG) / US dollar (USD)`.
- **List One's fund codes (IsFund) are left out** (ruled 2026-10-05 by Jens Nordmark (@nordmarj)), such as
  Bolivia's Mvdol and Switzerland's WIR.
- <a id="currency-own-article"></a>**Where List One assigns a country-level card no currency of its own, the
  card takes the currencies its own English Wikipedia article names as official or in use** (ruled 2026-12-17 by
  Jens Nordmark (@nordmarj)), read from a stored revision and cited by it. A commemorative or de jure-only issue
  is left out. Kosovo `Euro (EUR)`, Northern Cyprus `Turkish lira (TRY)`, Abkhazia and South Ossetia `Russian ruble
  (RUB)`, South Georgia and the South Sandwich Islands `Pound sterling (GBP)`.
  - Palestine writes all three currencies its article lists, in its order: `Israeli new shekel (ILS) / Jordanian
    dinar (JOD) / Egyptian pound (EGP)`.
  - The Sahrawi Arab Democratic Republic writes the currencies in use in the territory it holds, `Algerian dinar
    (DZD) / Mauritanian ouguiya (MRU)`, not the de jure Sahrawi peseta.
  - **A currency with no ISO 4217 code is written by its English Wikipedia article title alone**, on the card it
    was ruled for: Transnistria `Transnistrian ruble`, Somaliland `Somaliland shilling`.
  - Akrotiri and Dhekelia `Euro (EUR)`, read the same way (2026-12-21).
  - **A country-level card with no permanent inhabitants takes no currency from its article** (ruled 2026-12-21
    by Jens Nordmark (@nordmarj)): the Antarctic claims stay `-`, though the articles of Adélie Land, the British
    and Australian Antarctic Territories and the Ross Dependency name the currency of the state that claims them.
- **A subdivision takes a currency of its own only where it differs from its country card's** (ruled 2026-12-17
  by Jens Nordmark (@nordmarj)): Tristan da Cunha `Pound sterling (GBP)`, where the Saint Helena pound of its
  territory's card does not circulate.
- **A subdivision that the English Wikipedia's List of circulating currencies treats as a place of its own takes
  the currencies listed for it there, in that order, even where they are its country card's** (ruled 2026-12-21 by
  Jens Nordmark (@nordmarj)): Saint Helena `Saint Helena pound (SHP) / Pound sterling (GBP)`, Ascension Island
  `Saint Helena pound (SHP)`, and Bonaire, Saba and Sint Eustatius `United States dollar (USD)`. A place named only
  in brackets after its country, as Åland after Finland, is not listed as a place of its own. Every other
  subdivision follows the rule above.
- **The currency card** (ruled 2026-12-06 by Jens Nordmark (@nordmarj)): one card type of the Region note type,
  `place -> currency`, appended after the domain cards so no card's ord moves; 246 cards on 2026-12-06, one per
  filled `currency` cell (country cards only; seven with several currencies, all written on the back).
  - One way only: a currency is often shared (the euro by 36 country cards), so it cannot ask for one place.
  - Built as `place -> domain`: the place named as on `place -> capital`, the cell's whole value as the answer, the
    mnemonic and the fold, without the place's note.
  - In `World in Flashcards::Regions`, with the next release and its import steps, as the domain cards.
- <a id="currency-origin"></a>**A currency's name origin** (ruled 2026-12-17 by Jens Nordmark (@nordmarj)): where
  the currency's own English Wikipedia article says what it is named after, one sentence says so, in a field of its
  own, written once per ISO 4217 code and shown beside the answer of `place -> currency` and on the fold's currency
  line only: the quetzal is named after the resplendent quetzal, Guatemala's national bird.

<a id="calling-code"></a>
### `callingCode`

- **The ITU's country code, or a range that the ITU's plan gives the unit as its own** (`+599 7`). Never an
  ordinary area code.
- **A North American Numbering Plan member takes `+1` and the area code(s) that identify it**: `+1 264`; `+1
  809 / +1 829 / +1 849` (ruled 2026-09-30 by Jens Nordmark (@nordmarj)). The United States and Canada take
  `+1`.
- **The rulings of 2026-12-06** (by Jens Nordmark (@nordmarj)), after the whole column was measured against the ITU
  list:
  - **A code the ITU reserves for the unit by name counts as its own, where it is in use**: Palestine `+970` (the
    list's code 970, "Reserved for the Palestinian Authority"). The Vatican is `+39`, which it uses, and not `+379`,
    which is only reserved for it (narrowed 2026-12-28 by Jens Nordmark (@nordmarj)).
  - **The other integrated plans keep the bare code**: Russia and Kazakhstan `+7`, Curaçao and the Caribbean
    Netherlands `+599`, Norfolk Island and the Australian Antarctic Territory `+672`. Only the NANP members take
    their area codes; a subdivision's range of its own (Bonaire `+599 7`) is unchanged.
  - **An ITU note naming the unit gives it the code**, though it shares it: Christmas Island and the Cocos Islands
    `+61` (note i), Mayotte and the French Southern Territories `+262` (note j), Norfolk Island and the Australian
    Antarctic Territory `+672` (note g). A unit no ITU text names stays `-` ([No value of its own](#registry-none)).
- <a id="calling-code-cards"></a>**The calling code cards** (ruled 2026-12-06 by Jens Nordmark (@nordmarj)): two
  card types of the Region note type, `calling code -> place` and `place -> calling code`, appended after the
  currency card so no card's ord moves; one of each per filled `callingCode` cell, 242 on 2026-12-06 (four of them
  subdivisions: Bonaire, Saba and Sint Eustatius `+599 7/4/3`, Ascension `+247`).
  - **Both ways, a shared code included.** Twenty notes share a code with another (`+7` Russia and Kazakhstan,
    `+61` Australia, Christmas Island and the Cocos Islands, ...). Their `calling code -> place` cards are not left
    out or merged: a generated field, `callingCodeShared` (field 64), names the other places of the same code, and
    the back shows it under the answer (`Also: Kazakhstan`), so the card is one-to-several with no special
    handling. It is empty where the code is the note's alone. It is derived on every build from the whole table's
    `callingCode`, joined on the codes (never typed, so it cannot drift); where the note has several codes, each
    name carries the one it shares (Saint Helena: `Also: Ascension Island (+247)`). A NANP area code is its own
    code, never shared with a bare `+1`.
  - **The code as stored** is asked and answered, the NANP area code included (`+1 264` Anguilla).
  - **Built as the domain cards**: `calling code -> place` answers with the place, its note and the map;
    `place -> calling code` names the place as `place -> capital` does and answers with the cell's whole value, the
    mnemonic and the fold, without the place's note.
  - In `World in Flashcards::Regions`, with the next release and its import steps, as the domain cards.

<a id="cctld"></a>
### `ccTld`

- **Only a domain that IANA classes as country-code**, ASCII only. Internationalised ccTLDs are skipped, so
  Russia is `.ru`, not `.ru / .рф`.
- A domain never delegated is not written (`.xk`, `.bl`, `.eh`).
- **Internet domain cards** (ruled 2026-12-05 by Jens Nordmark (@nordmarj)), from the filled `ccTld` cells: 245
  domains on 2026-12-05 (244 countries and territories and Ascension's `.ac`), each held by one unit, all in IANA's
  Root Zone Database that day:
  - two card types of the Region note type, appended after its others so no card's ord moves: `domain -> place`
    and `place -> domain`. A note gets them only where its `ccTld` is filled. The owner weighed a separate Basic
    note type and chose these: the cards share the note's fields and its review history;
  - both ways: the domain asks for the place (`.ch` -> Switzerland) and the place for the domain;
  - the back of `domain -> place` is the usual place answer of the text and map cards; `place -> domain` names the
    place as `place -> capital` does and answers with the domain, its mnemonic and the fold, without the place's
    note, which is about the place and not its domain (ruled 2026-12-06 by Jens Nordmark (@nordmarj));
  - the cards are in `World in Flashcards::Regions`, beside the note's other cards;
  - they ship with the next release. Adding card types changes the note type, so its notes carry the import steps
    of 2026-12-02: "Merge note types" and "Update notes: Always".

<a id="registry-none"></a>
### No value of its own

- **`-` is written wherever no registry assigns the unit a value of its own** (ruled 2026-10-05 by Jens
  Nordmark (@nordmarj); see [the none-found convention](#none-found-convention)). This covers most
  subdivisions. Examples: no ITU code or range (Åland, the Crown Dependencies, Saint Helena).
- A value the unit only shares with its country belongs on the country card.
- A country-level card's currency, and a subdivision's that differs from its country's, have their own rules
  ([currency](#currency-own-article)).

---

<a id="captions-notes"></a>
## 12. Captions, notes and `mem`

<a id="captions"></a>
### Captions (the caption ruling)

Ruled 2026-09-26 by Jens Nordmark (@nordmarj).

- **A caption is written only where it tells the learner something**:
  - the region has several flags or emblems (a state flag against a civil flag, a seal against arms);
  - the design is shared with another place;
  - the flag is a plain field that could be anyone's.

  A single ordinary flag gets no caption.
- **Sentence case** (`State flag`, `Civil ensign`, `Coat of arms`). Never the region's name, never a blazon or
  a description. *The 2026-09-26 normalisation* rewrote existing captions to this form. It applied the
  convention and was not a ruling on any single picture.
- **The level is automatic** (ruled 2026-09-26 by Jens Nordmark (@nordmarj)). Every caption opens with `Flag of
  a country or territory`, `Flag of a subdivision`, `Flag of an area within a country` or `Flag of a second-level
  subdivision` (or `Emblem of …`), composed when the deck is built. A flag or emblem question must have one answer.
- <a id="shared-flag-ruling"></a>**The shared-flag ruling** (2026-09-17, by Jens Nordmark (@nordmarj)). A
  genuinely shared flag names its other holders: `Also flown by Dubai`. This makes the answer unique.
- <a id="near-duplicates"></a>**Near-duplicates are named only at their own level** (ruled 2026-09-26 by Jens
  Nordmark (@nordmarj)).
  - Identical pictures: `Same design as the flag of X`.
  - Pictures differing only in shade or ratio: `Near-identical to X's flag`.
  - A small emblem difference: nothing.
  - Every look-alike at the same level is named, in any country, with no cap on the count. This replaced *the
    groups-of-two-or-three rule*. Pairs a learner can tell apart are not named.
  - **Look-alikes are found on the rendered pixels, never the filename.**
- <a id="composed-captions"></a>**A caption naming other cards is composed at build time** (ruled 2026-11-29 by Jens Nordmark (@nordmarj)). The table
  stores the named cards' codes; the build writes each one's current answer, listed as `Name (Country)` and joined
  by commas and a final `and`: `Andalusia (Spain), Comayagua Department (Honduras) and …`. The build refuses a
  caption that names a card no longer in the deck, or one that no longer has that picture.
  - The stored form is `{CODE}`, `{flag: CODES}` or `{emblem: CODES}`, with a slot as `CODE@flag2`.
  - A named card in the card's own country is written without its country, since the front hides the country
    behind "Show country" (ruled the same day).
  - A qualifier takes the country inside it: `Cartago (province, Costa Rica)`.
- <a id="capital-city-caption"></a>**A shared emblem never names the answer** (ruled 2026-11-29 by Jens Nordmark (@nordmarj)): where the other holder is the
  card's own capital, the caption reads `Also used by its capital city`, not `Also used by the city of X`. Where a
  department and one of its provinces share a name and a picture, the captions read `Also flown by one of its provinces`
  and `Also flown by its department`, with `borne` for an emblem (ruled 2026-12-30 by Jens Nordmark (@nordmarj);
  Arequipa, Cusco, Huánuco).
- <a id="namesake-capitals"></a>**The capital caption (`descCapital`) tells the same city from a namesake by
  distance** (ruled 2026-11-29 by Jens Nordmark (@nordmarj)):
  - another card of the same level whose capital lies within 15 km of this one's `capitalCoord` has the same city:
    `; also the capital of X` (Brussels, Chandigarh, Simferopol). Measured over the 109 pairs on 2026-11-29: the
    same cities lie 0-4.9 km apart, the nearest namesakes (Żebbuġ on Malta and on Gozo) 28.8 km; the threshold was
    ruled 2026-11-29 by Jens Nordmark (@nordmarj), "15 km", over the "about 30 km" first proposed;
  - a name that ends with its type word takes "the" in that sentence, `the Flemish Region` (ruled 2026-11-29), `the
    Sarah Baartman District Municipality` (ruled 2026-12-25 by Jens Nordmark (@nordmarj));
  - a farther one is a namesake: `; a city of the same name is the capital of X`, or `; cities of the same name are
    the capitals of X and Y`; a distance that cannot be measured is worded as a namesake.

<a id="note-field"></a>
### The `note` field (the note ruling)

Ruled 2026-09-26 by Jens Nordmark (@nordmarj); widened 2026-09-30.

- **Most cards have no note.** A note is short, cited context that the answer needs:
  - a contested or unrecognised status, a sovereignty dispute included (2026-09-30): *"Sovereignty disputed by
    Spain; on the UN list of non-self-governing territories"*;
  - a split or seasonal capital;
  - a recent rename or merger;
  - a shared flag.
- A first-person remark imported from geosiwk is rewritten as cited context where it carries a needed fact, and
  dropped otherwise.
- **A note is a sentence, and ends with a full stop**, which the build adds where the cell has none (ruled 2026-11-29 by Jens Nordmark (@nordmarj)).
- **The project's own map words stay out of learner text**: a note or caption says "territory", never "ground"
  (ruled 2026-11-29 by Jens Nordmark (@nordmarj)).

<a id="picture-meanings"></a>
### Picture meanings (`flagMeaning1..5`, `emblemMeaning1..2`)

Proposed and ruled 2026-12-01 by Jens Nordmark (@nordmarj); details ruled 2026-12-02. A short text on why a flag or
emblem looks as it does, as a hook to remember the picture by.

- **Where it shows:** only on the answer side of that picture's own card, and on the website. It never shows on a
  question side, because the explanation usually names the answer.
- **One field per picture slot:** `flagMeaning1..5` and `emblemMeaning1..2`, beside `descFlag1..5` and
  `descEmblem1..2`. Each card shows only its own picture's text.
- **The text:**
  - It is in the project's own words, never quoted, and is 20-35 words long.
  - It is one or two sentences, ending with a full stop.
  - It opens with the picture's elements, not with the place's name, which the back already shows. The name appears
    only where the sentence needs it.
  - A secondary slot says only what sets it apart (a naval ensign, a reverse side, the lesser arms).
- **Official first, popular readings marked.**
  - The text rests on the adopting law, the constitution or a government page where one exists, and otherwise on
    Flags of the World or on Wikipedia's cited text.
  - A reading that no official source gives is worded as such: "often read as …", "popularly said to …".
  - Where the official definition and the common story differ, the text gives the official one.
- **The basis of each text** is recorded in the pilot and run files, not in a note field:
  - `official`: an official text states it;
  - `mixed`: partly official, partly popular;
  - `popular`: no official source gives it;
  - `history`: a cited account of how the design came about, with no claim about what it stands for (ruled
    2026-12-02).

  Only a `popular` or `mixed` text carries the marker.
- **An official text seen only in a quotation counts as official** where the quoting source names the law or
  statement (ruled 2026-12-02). `#why` says, for example, "as quoted by FOTW", and links the original too where it is
  online.
- **A government text seen only as a citation counts as official** where a cited source, such as Wikipedia,
  attributes the meaning to that text and the text itself can't be fetched (ruled 2026-12-02). `#why` names the
  citing source and links the cited text.
- **Robots:** a site's robots.txt is read for Claude-User, the agent that fetches on a user's behalf (ruled
  2026-12-02). A site that bars only ClaudeBot, the training crawler, may be fetched. A site that bars Claude-User
  or every agent, or whose robots.txt can't be read, is never fetched. A URL that a fetched page cites may be
  listed in `#why` without being fetched.
  - **Only robots.txt binds** (ruled 2026-12-04 by Jens Nordmark (@nordmarj)): a `Content-Signal` header such as
    kenyalaw.org's `ai-input=no` does not bar a Claude-User fetch that robots.txt allows. The six Kenyan county
    Acts the run had left unread (Nyandarua, Turkana, Nakuru, Mombasa, Trans-Nzoia, Uasin Gishu) were sought the
    same day, but kenyalaw.org's robots.txt then answered 403, which bars the fetch, and no other host serves them:
    they are on the hand-read list, and their slots stay as they were.
- **A saved PDF is a download** (ruled 2026-12-04 by Jens Nordmark (@nordmarj)). Where WebFetch can't read a PDF
  and saves the file instead, reading that file, or text extracted from it on this computer, counts as downloading
  it, which needs the owner's yes per file. A row that rests only on such a reading is not merged; the PDF goes on
  the list of sources to read by hand.
- **A library's or museum's text is not the unit's own** (ruled 2026-12-04 by Jens Nordmark (@nordmarj)). A
  public body's library or museum, a prefectural library's reference answer or a state museum's page, describes
  the symbols; it does not set them. A meaning that rests on it is `popular`, unless it quotes the official text by
  name.
- **The final robots check** (ruled 2026-12-04 by Jens Nordmark (@nordmarj)): `robots_check.py` may read the
  robots.txt of every domain the merged rows cite, one request per domain, for Claude-User. It is a second look
  after the agents' own checks; a domain it finds barred or unreadable has its rows re-sourced.
  - **The longest rule wins** (ruled 2026-12-04 by Jens Nordmark (@nordmarj)): a robots.txt is read as RFC 9309
    and Google read it, so the longest matching rule decides and `Allow` wins a tie; a reader that takes the first
    rule in the file is wrong. On the 2026-12-04 check, Python's first-match parser flagged 20 read pages (Seoul,
    Daejeon, njt.jog.gov.hu, Kabar, Nigerian Finder, Mamoudzou, Tristan da Cunha) that a longer `Allow` covers:
    they stay.
  - **A robots.txt the script cannot read does not undo the agents' reading** (ruled 2026-12-04 by Jens Nordmark
    (@nordmarj)): on the 2026-12-04 check the script could not read 343 domains' robots.txt (certificate chains
    Python does not complete, 403s and HTML pages served to a script, timeouts); the agents had read each one with
    WebFetch before fetching, and their reading stands. The report lists the domains.
- **Countries first, then subdivisions** (ruled 2026-12-02). The subdivisions follow country by country. In the
  owner's words, "Subdivisions are the hard ones to remember, due to their number and lesser prominence." The first
  batch is Sweden, Norway, Finland and Germany, and the run then keeps going, country by country (ruled 2026-12-02).
- **Updating to the release that adds these fields** takes two import options: tick "Merge note types" and set
  "Update notes" to "Always" (ruled 2026-12-02). Tested on a scratch collection with Anki 26.9.2's own library:
  - With these options, every note updates and review history is kept. The next sync is a one-way full sync.
  - With the default options, no note updates and Anki adds an empty second note type.
  - Releases after that one update with the default options again.
  - The release notes and the decks README give the steps.

<a id="mem"></a>
### `mem`

`mem` is the learner's own field (ruled 2026-09-26 by Jens Nordmark (@nordmarj)). The project leaves it empty.
geosiwk's maintainer notes there were dropped (2026-11-15).

---

<a id="flags-and-emblems"></a>
## 13. Flags and emblems

<a id="whose-picture"></a>
### Whose picture it is

- <a id="council-flag-ruling"></a>**A council's flag is the unit's flag** (ruled 2026-09-17 by Jens Nordmark
  (@nordmarj)). This holds where the council is the unit's own statutory government,
  governing that ground and no other. It never covers a ministry's, agency's or party's mark, nor a separatist
  body's.
  - **So is a council's logo, as the unit's emblem**, where a device survives the masking of the name (ruled
    2026-10-13 by Jens Nordmark (@nordmarj)).
- <a id="national-flag-refusal"></a>**The national-flag refusal** (ruled 2026-09-17 by Jens Nordmark
  (@nordmarj)). A unit's flag or emblem is never its country's own national flag or emblem: a dependency or
  subdivision that flies its sovereign's flag has no flag of its own on its card. The country is found by code,
  and a picture is refused where it is the same picture as the national one.
- <a id="appointed-administration"></a>**The appointed-administration ruling** (2026-10-13, by Jens Nordmark
  (@nordmarj)). An appointed administration's mark counts where it is the unit's only government.
- **A Turkish governorship's logo is the province's emblem**, and **an Omani governorate's own logo is the
  governorate's** (ruled 2026-09-27 and 2026-10-01 by Jens Nordmark (@nordmarj)).
- <a id="tabuk-ruling"></a>**The Tabuk ruling** (2026-10-02, generalised 2026-10-18, by Jens Nordmark
  (@nordmarj)). A capital city's municipal mark is not the province's: a Saudi regional amanah's logo is not
  the province's emblem.
- <a id="not-every-banner"></a>**Not every banner is a government's.** None of these is the region's:
  - a ministry's logo, a development agency's brand mark, a political party's banner, a fan design;
  - a team's banner (2026-10-21);
  - an intercommunal authority covering the same ground;
  - a separatist body's flag. A file credited to a separatist body's site is rejected (ruled 2026-10-18 by Jens
    Nordmark (@nordmarj)).
- <a id="addu-ruling"></a>**The Addu ruling** (2026-10-19, by Jens Nordmark (@nordmarj)). A brand mark on a plain
  field is no unit's flag. Auckland's and Waikato's council logos on white are examples (2026-10-28).
  A council's arms on white are not a brand mark: where a source shows them flown as the council's flag, they are
  its flag, the name masked; South Africa's Buffalo City, Nelson Mandela Bay, Xhariep and iLembe are examples
  (ruled 2026-12-22 by Jens Nordmark (@nordmarj)). The flags of Argyll and Bute and of Monmouthshire are composed so
  (ruled 2026-12-29 by Jens Nordmark (@nordmarj)).
- <a id="generic-logo-ruling"></a>**The generic-logo ruling** (2026-10-13, by Jens Nordmark (@nordmarj)). A
  generic logo that every unit of a country shares, differing only in the name (the national arms with the
  province's name), is not the unit's emblem. A town's own arms are not covered by this ruling. Rwanda's 30 districts
  have no emblem for this reason (ruled 2026-12-29 by Jens Nordmark (@nordmarj)).
- <a id="coextensive-capital-ruling"></a>**The coextensive-capital ruling** (2026-09-17, by Jens Nordmark
  (@nordmarj)). A region coextensive with its capital takes the capital's insignia: Banaadir is Mogadishu, and
  Mariehamn's sub-region is the town. Whether the two coincide is settled from the ground.
  - León's and Rivas's departments in Nicaragua take their capital city's arms as shared (ruled 2026-10-19 by
    Jens Nordmark (@nordmarj)), since the departments have no government of their own.
  - **Extended to every department with no government of its own** (ruled 2026-12-04 by Jens Nordmark
    (@nordmarj)): El Salvador's departments, and Nicaragua's other departments (among them Jinotega, Boaco,
    Estelí, Managua, Granada and Nueva Segovia), take their capital's flag and arms where they use them.
- <a id="capital-rule"></a>**Otherwise the capital's file is not the region's** (*the capital rule*). A file
  the region's own Wikidata item names counts as the region's. So does a filename carrying the unit type or
  the region's name. Sofia Province is still refused its city's flag.
- <a id="peru-pictures"></a>**Peru's provinces and departments** (ruled 2026-12-29 by Jens Nordmark (@nordmarj)). By
  Ley 27972, art. 3, the provincial municipality governs the province and its capital's own district, so a picture
  filed under the capital's name is the province's own. A department shows its capital city's picture only where the
  regional government uses it as its own (Cusco). A picture the two share is used on both cards.
- <a id="england-pictures"></a>**England's ceremonial counties** (ruled 2026-12-29 by Jens Nordmark (@nordmarj)). A
  county has no council of its own, so it shows a flag or emblem only where that is official for the county or in
  established use for it.
  - The registered flag of the historic county of the same name is shown, its meaning saying whose it is.
  - Greater Manchester's and Tyne and Wear's flags are unofficial, and their meanings say so.
  - A council's arms are not the county's. East and West Sussex and North, South and West Yorkshire do not show the
    flag of historic Sussex or Yorkshire.
- **A Welsh council's card may show its county's registered flag** where the county has the council's name and nearly
  its land, the meaning saying whose it is: Anglesey, Pembrokeshire (ruled 2026-12-29 by Jens Nordmark (@nordmarj)).
- <a id="portugal-ruling"></a><a id="official-flags-kept"></a>**If official, it is kept** (ruled 2026-11-17 by
  Jens Nordmark (@nordmarj): "if official we keep them"; also cited as *the Portugal ruling*).
  - **An officially adopted flag or emblem is kept**, even where it is a curiosity flown nowhere.
  - **A flag flown at official events though never formally approved is shown**: Lanzarote's and Fuerteventura's.
    Easter Island's flag and Alsace's banner are shown too, and their meanings say what is known of their adoption
    (ruled 2026-12-31 by Jens Nordmark (@nordmarj)).
  - The flags of the Canary Islands' islands show the arms, but for Tenerife's, which officially leaves them out
    (ruled 2026-12-31 by Jens Nordmark (@nordmarj)).
  - **A flag that no source shows officially adopted, and that is flown nowhere, is not the unit's.** This
    covers a hypothetical design and a compiler's drawing. An example is a Jersey parish banner that FOTW calls
    "not confirmed by photographic evidence" (2026-10-19).
  - This narrows the Portugal ruling of 2026-10-03, which had skipped district flags as "curiosities flown
    nowhere" whether official or not. The owner may revisit whether official curiosities are excluded.
  - **Portugal's districts still have no flag or emblem on their own ground.** They have had no government since
    2011, so [the no-government rule](#no-government-no-flag) gives tier B. The capital city's insignia is not
    a district's either (2026-10-03).
- **Both the seal and the coat of arms belong on a card** (2026-09-14; restated 2026-10-07 by Jens Nordmark
  (@nordmarj)). A state with both takes both, one per emblem slot. This is the verdict `both`. An official seal
  is included as the second emblem even where arms exist.
- **A picture in the wrong role is moved, not discarded** (2026-09-17).
- <a id="historical-range"></a>**A bracketed year range marks a picture as historical only when the range
  closes on a year** (2026-09-17; refined 2026-10-19 by Jens Nordmark (@nordmarj)). `(2025-)` and
  `(1971–present)` are current.
- **A pre-merger Vietnamese logo is not the merged province's** unless the new unit adopted it. Continued
  official use counts as adoption (2026-10-03).
- **Where geosiwk has a current picture, it is the better card.** A Commons file replaces it only on evidence
  that it is outdated. <a id="premasked"></a>**A copy that arrived with its legend blanked is replaced by its
  unredacted original**, masked to the name only (ruled 2026-10-06 by Jens Nordmark (@nordmarj); 365 replaced
  as one block on 2026-11-15).
- A choice put forward from a page ranks below a person's choice.

<a id="layers"></a>
### Sources and layers

- **Layer order** (ruled 2026-09-27 by Jens Nordmark (@nordmarj)). A later source gives a role only where every
  earlier one has nothing for it:
  1. checked files;
  2. Wikimedia Commons;
  3. government sites;
  4. this project's own compositions and redraws;
  5. Flags of the World.
- **No social media**, archived copies included.
- **A government file is used exactly as published.** Each row names the page and a stored snapshot.
- <a id="compose"></a>**Composed flags are allowed, with a recipe** (ruled 2026-09-27 and 2026-10-13 by Jens
  Nordmark (@nordmarj)).
  - Allowed: tribands, diagonal fields and bands, a turned emblem, and a published logo recoloured to one
    colour (recolouring counts as composing).
  - Every colour, ratio or turn that FOTW does not state is recorded as a choice.
- <a id="crop-rule"></a>**The crop rule** (ruled 2026-10-13 by Jens Nordmark (@nordmarj)). An emblem seen only in
  a lockup or a photograph is cropped from the publication where it is at least about 150 px; otherwise it is
  left empty.
- <a id="fotw-images"></a>**Flags of the World**:
  - **Its drawings are a source** (ruled 2026-10-19; terms used as written since 2026-10-21, by Jens Nordmark
    (@nordmarj)). Each row names the contributor and "FOTW Flags Of The World website at
    https://www.fotw.info/".
  - **The 5% limit in FOTW's terms counts the images the deck ships**, not the images stored.
  - **A FOTW drawing ranks above an unfree file.**
  - **An emblem cut out of a FOTW flag drawing counts from 140 px**, measured on its longer side. It is presentation,
    not alteration. It may be cut without the flag's field round it (both ruled 2026-12-19 by Jens Nordmark (@nordmarj)).
  - **A contributor's own drawing counts**, even where it was drawn from a photo posted on social media. A
    picture that another source only "located", "sent" or "posted" is not a contributor's.
  - **A picture FOTW calls "not confirmed by photographic evidence" is not used.**
- **A free file named by a non-English infobox is fine. A non-free upload on any wiki except English Wikipedia
  is refused** (ruled 2026-10-18 by Jens Nordmark (@nordmarj)).
- A dead government site's page or file may be used as the Wayback Machine archived it. A site whose
  robots.txt refused us is refused in the archive too.
- **A file matched only by a Commons category is matched by category membership, never by its name.**

<a id="licence-ruling"></a>
### Licences (the licence ruling)

Ruled 2026-10-20 by Jens Nordmark (@nordmarj). **Every picture the deck ships must be shareable, at least
non-commercially.**

- **What is replaced.** `Fair use` files, `No licence stated` files (and compositions from them) and
  `PD-Amtliches Werk` files are replaced. A blank licence is looked up.
- <a id="fair-use-ruling"></a>**This supersedes the fair-use ruling** (2026-09-17; confirmed superseded
  2026-11-17 by Jens Nordmark (@nordmarj), as is the `PD-Amtliches Werk` acceptance below). That ruling kept English
  Wikipedia's non-free uploads as `Fair use`, to be pulled if the deck were shared.
- **It also supersedes the acceptance of `PD-Amtliches Werk` files** (2026-10-19). That acceptance rested on
  German law, not the source country's.
- **The routes to a shareable picture, in order**:
  1. a free file found elsewhere;
  2. public domain under the source country's own law on official symbols, with the statute stored and cited;
  3. our own redraw: a flag from its design, arms from their blazon, a logo or seal redrawn.

  A picture with no route is dropped, but only after the whole set has been measured.
- **Rulings of 2026-10-21 (Jens Nordmark (@nordmarj))**:
  - **A Commons licence tag is taken as stated**, unless a deletion request is open.
  - **A file that is free only in the United States is not used** (ruled 2026-12-22 by Jens Nordmark (@nordmarj)).
  - **A FOTW drawing is a free file**, and so is an emblem cut out of one.
  - **Laws that free a country's official symbols**:
    - Nigeria's Copyright Act 2022 s. 3(c) frees the States' seals and arms and the FCT emblem, but not the
      Rivers State logo.
    - Moldova's Law 230/2022 art. 8(c) frees the districts' arms and flags.
    - Cameroon's Law 2000/011 s. 3(4)(c) frees the regional emblems.
    - Cambodia's Law on Copyright of 2003 art. 10 leaves official orders unprotected; we read the provincial seals they
      set as free (ruled 2026-12-19 by Jens Nordmark (@nordmarj)).
  - **A free re-interpretation of a pictorial device is no free file.** There is no "too simple to copyright"
    route.
  - The Turkish governorships' shared terms forbid copying, so their logos are redrawn where FOTW has no
    drawing of the logo in use (ruled 2026-12-19 by Jens Nordmark (@nordmarj)).
- <a id="redraws"></a>**Our own redraws** (ruled 2026-10-23 by Jens Nordmark (@nordmarj)):
  - **Licence and credit**: hand-written SVG under CC0, credited "drawn by World in Flashcards Map Renderer".
    Each carries a recipe: the design source and its cite, the colours, the simplifications and the lettering.
  - **A simplification is fine; a changed shape is not.**
  - **A redraw must be simple enough not to look like a copy** (ruled 2026-12-19 by Jens Nordmark (@nordmarj)). A
    design as such is not protected, but a near-identical drawing of a modern original is no route to a shareable
    picture by itself.
  - **A free picture replaces a redraw only where it shows the emblem in use**: not an older version, other colours or
    a coarse likeness (ruled 2026-12-19 by Jens Nordmark (@nordmarj)).
  - **Names are left out.** Mottos are kept, as paths.
  - **Initials drawn as the device are design.**
  - **A scene with figures, or a photo collage, gets one draft.** It is dropped if the draft is poor. **An
    emblem built from photographs** takes another free source first (FOTW, then a web search), else a stylised
    redraw, which is dropped if it does not look good (ruled 2026-10-21 by Jens Nordmark (@nordmarj)).
- **Every non-FOTW picture's credit names its licence and our changes** (ruled 2026-11-15 by Jens Nordmark
  (@nordmarj)): `[CC BY-SA 4.0; changes: keyline added, name masked on the question]`.
- **A picture's credit reaches the note's `source`.**
- **A picture or recording whose page names no author is credited to its uploader, and says so**: `uploaded by
  <uploader>; no author stated` (ruled 2026-12-28 by Jens Nordmark (@nordmarj)).

<a id="no-image"></a>
### A region with no flag or emblem of its own

`no_image.tsv` records a ruling that a region has none. **A file found later always outranks it.**

- <a id="no-government-no-flag"></a>**A unit with no government of its own flies no flag of its own** (ruled
  2026-09-27 by Jens Nordmark (@nordmarj); *the flag ruling of 2026-09-27*). Each row names its tier:

  | tier | evidence |
  |---|---|
  | **A** | a source says there is none: *"The province has no official flag"* |
  | **B** | a law or official definition shows that no body exists which could adopt one |
  | **C** | only secondary sources show that |

- **A silent source is not evidence.** A sentence about flags says nothing about emblems. The sentence must be
  about this unit and still true.
- **A region's own FOTW page outweighs a seed ruling** (ruled 2026-09-27 by Jens Nordmark (@nordmarj)).
- <a id="provisional"></a>**Provisional**:
  - **An emblem searched for in every source and not found is provisionally empty** (ruled 2026-10-06 by Jens
    Nordmark (@nordmarj); *the 2026-10-06 rule*, *the provisional-emblem rule*). This applies where the unit's
    body could bear one. Its `#note` starts `provisional`, and it carries no tier.
  - **So is a flag searched for in every source and not found** (ruled 2026-10-18 by Jens Nordmark
    (@nordmarj)).
  - **So is a flag or emblem known to exist with no usable file.** Its reason says where it was seen (Facebook
    only, a dead site, an unsourced drawing, no licence, below the crop floor).
- <a id="emblem-is-flags-charge"></a>**An emblem that exists only as the central charge of the flag the card
  draws is left empty, decided** (ruled 2026-10-18 by Jens Nordmark (@nordmarj)). It is not repeated. **So is an
  emblem that is the flag itself in a frame** (Sri Lanka's LK-43, ruled 2026-11-29 by Jens Nordmark (@nordmarj)).
  Arms that stand on the flag and also exist as a drawing of their own are kept as the emblem (Peru's provinces, ruled
  2026-12-29 by Jens Nordmark (@nordmarj)).
- **A role whose only picture a ruling dropped is decided**, and its reason names the ruling. A flag whose only
  device is a dropped logo goes with it.
- **Country blocks** (each by Jens Nordmark (@nordmarj)). The tier is written per row; these set the pattern:
  - **China's 30 mainland province-level units: no flag and no emblem, tier B** (2026-10-03). They come under
    the national ban of 18 November 1997 on local flags and emblems. Hong Kong and Macao are exempt; Tibet is
    included (2026-10-07). **Its 332 prefecture-level cards have none either** (2026-12-23): a
    city's logo is its name in calligraphy, not an emblem.
  - **Slovenia's 12 statistical regions: none** (2026-10-01).
  - **The units new in 2024-2026 have none** (2026-10-21). Angola's four new provinces and Guinea's Siguiri and
    Beyla are tier B; Congo's three new departments are provisional.
  - **The Maldives' atoll councils were abolished on 27 May 2026**, so the units are tier B (2026-10-21). An
    abolished council's mark is no longer current.
  - **Palestine's 16 governorates fly no flag, tier A, and their emblems are provisional** (2026-11-17). Every
    office mark seen was the State's eagle.
  - **Algeria's 11 wilayas of 2026 are re-checked after their assemblies are elected on 28 November 2026.**

---

<a id="masking"></a>
## 14. Masking lettering that names the answer

On the question side, lettering that names the region is painted out. The picture as published is kept in the
`…Full` field for the answer side.

<a id="masking-scripts"></a>
### Which scripts are read (the masking-script rule)

Ruled 2026-09-28 by Jens Nordmark (@nordmarj). A picture's lettering is read in its country's scripts, then in
every script the card's own native name is written in. Malaysia's and Brunei's are read in Jawi too (2026-09-26).
A recogniser that is only a finder counts a reading only where it reads the card's name.

<a id="masking-rules-2026-09-16"></a>
### The masking rules of 2026-09-16/17

- <a id="geographic-outline-ruling"></a>**A geographic outline is not lettering** (2026-09-16; *the
  geographic-outline ruling*). A region drawn on its own flag stays.
- <a id="cannot-be-masked"></a>**A picture that cannot be masked cleanly is kept, not dropped** (2026-09-16).
  This is subject to the legibility rule below.
- <a id="hand-boxes"></a>**Lettering the detector missed or misread is boxed by hand** (2026-09-16). A hand row
  in `masks.tsv` keeps the literal phrase "by hand". Its `kind` is one of these:
  - `hand`;
  - `exact`, painted exactly as drawn, with the ground estimated round the letters;
  - `clone DX DY`, filled from the picture that far away;
  - `keep`, restoring a thin line unpainted.

  A box may be four corners, an `arc` or a `band`. `clone` and `keep` were added 2026-11-15 by Jens Nordmark
  (@nordmarj).
- **The paint is the ground the lettering sits on**, not the field around it (2026-09-17).

<a id="latin-legibility-ruling"></a>
### Lettering a learner can read (the Latin-legibility ruling, the script ruling)

Ruled 2026-09-17 by Jens Nordmark (@nordmarj); refined 2026-09-26.

- **Mask wherever a distinctive device survives.**
- **Where a name in Latin letters is the only thing that tells a picture apart from its country's other
  subdivisions', the picture stays unmasked.** A pure wordmark is included. A card that teaches by reading is
  poorer, but still a card.
- **Where the only distinction is lettering in another script, the picture is dropped.**
- The cases that set it: Nigeria's `GOVERNMENT OF X STATE` seals with the national arms inside are kept
  unmasked; India's state emblems, which differ only by the state's name in Devanagari and other scripts, were
  dropped.
- <a id="japanese-emblem-ruling"></a>**A character stylised into an official symbol is a design, not text**
  (2026-09-26; *the Japanese-emblem ruling*). Kyoto's 京 and Nara's ナ are examples.
  <a id="keelung-ruling"></a>**The Keelung ruling** (2026-09-29) applies this to Keelung's stylised `基隆`.
  Lienchiang's logo, masked to the `馬祖` wordmark in Chinese script, is dropped.

<a id="name-only-rule"></a>
### Masks cover the name, and nothing else (the name-only rule)

Ruled 2026-09-26 by Jens Nordmark (@nordmarj).

- **Only the region's name is painted.** A line box holding more is narrowed to the name.
- **Left unpainted**: mottos, dates, the country's name and type words.
- **A capital's name is painted only where the region is its capital.**
- <a id="type-phrase-never-masked"></a>**A type phrase is never masked** (ruled 2026-11-15 by Jens Nordmark
  (@nordmarj)): `ESTADO DE`, `GOBIERNO REGIONAL DE`, `REGIONE`. This holds even where `placeOri` carries the
  phrase, because every sibling's picture shares it.
  - One exception: **a type phrase that names the only unit of its kind is masked like the name**, as Honiara's
    `NATIONAL CAPITAL` (ruled 2026-11-19 by Jens Nordmark (@nordmarj)).
  - **On the card of an area within a country the type phrase stays**, though it is the only one in its country:
    Nevis's `ISLAND ADMINISTRATION` (ruled 2026-12-29 by Jens Nordmark (@nordmarj)).

<a id="what-counts-as-the-name"></a>
### What counts as the name

Ruled 2026-09-26 by Jens Nordmark (@nordmarj).

- **Initials are the name**: `РС`, `SP`, `N★C`. <a id="gpaa-cers-rule"></a>**A unit's seal may write its
  initials together with its type words** (`GPAA`, `CERS`, `PTRC`). From four letters, these count as the name
  too (ruled 2026-10-06 by Jens Nordmark (@nordmarj); *the GPAA/CERS rule*).
- **The rest of an official long name is the name too** (PH-14's `…MUSLIM MINDANAO`, GUM.16_1's `TUMON - HARMON`),
  **and so is a motto's word that names the place** (La Paz's `PAZ`) (ruled 2026-11-29 by Jens Nordmark (@nordmarj)). An authority's initials with its type
  words are masked like a seal's (PH-00's `MMDA`, Martinique's `CTM`, Zanzibar's `S M Z`).
- **A unit's official number is the name too**, where it stands beside or for it: France's departments (2026-12-11),
  Paraguay's and Chile's Coquimbo (`VIII DEPARTAMENTO`; ruled 2026-12-25 by Jens Nordmark (@nordmarj)).
- **A Latin form is masked where it is almost the modern name** (`AGRIGENTV`, `Viterbum`, `MESSANÆ`; ruled 2026-12-25 by
  Jens Nordmark (@nordmarj)), and kept where it is not (`OSCA` for Huesca; 2026-12-10).
- **Another form of the name is masked only if a learner could read the answer off it**: `MNI SOTA` is masked;
  `CALPE` is not. `M.T.S.N.` is not the name (2026-09-29).
- **Lettering in a script that no recogniser reads is still lettering.** It is masked by hand and checked by
  eye.

<a id="masking-limits"></a>
### Limits on the name-only rule

- <a id="low-resolution-scroll"></a>**A low-resolution scroll may lose its whole line** (ruled 2026-09-28 by
  Jens Nordmark (@nordmarj)). This covers sources of 180-300 px, where name-only paint scars the scroll.
- <a id="ring-band-ruling"></a>**A ring's lettering band may be painted whole** (ruled 2026-09-29 by Jens
  Nordmark (@nordmarj)), where letter-by-letter paint damages it.
- <a id="name-drawn-as-design"></a>**A name drawn as the design is kept** (ruled 2026-09-29 by Jens Nordmark
  (@nordmarj)). Examples: Ica's vine stems, the Cordillera's `CAR`, Mersin's wordmark. Further cases:
  - Ilinden's large И (2026-10-06).
  - Gyeonggi's ㄱㄱㄷ (2026-10-07).
  - Republika Srpska's gold `РС` monogram and Santiago Metropolitan Region's `GRM` (2026-11-15).
- **A scar over the name is accepted where no paint does better**: Kericho's flag and Demir Hisar's emblem
  (2026-10-06), Struga's emblem (2026-10-18).
- **A patch over the name itself is not damage**, however visible. A card that answers itself is worse than a
  scar.
- Card examples, each ruled by Jens Nordmark (@nordmarj):
  - Pasco's emblem masks `CERRO DE PASCO` whole (2026-11-16).
  - South Dakota's seal keeps `THE MOUNT RUSHMORE STATE` (2026-11-16).
  - Crete's flag is kept unmasked (2026-10-19).

---

<a id="maps"></a>
## 15. Maps

Maps are drawn by the World in Flashcards Map Renderer. These rules decide what a map shows. The tables named
here list the cards each rule applies to. **Where a rule applies only to listed cards, the list decides, never
a threshold worked out when the map is drawn.**

<a id="map-style"></a>
### The set

- **Every map follows one specification**: an equal-area projection centred on the region; the region
  highlighted with its siblings around it; a locator; and a detail panel where the region is small.
- **A subdivision card always shows its own region on the main map.**
- **A card must not give the answer away.** It shows context, never a label.

<a id="which-dataset"></a>
### Which dataset draws each card

- **Each country's subdivisions come from one named dataset.** The choices are GADM, geoBoundaries, Overture
  Maps, OCHA COD-AB and the World Bank. A dataset is chosen per country on evidence of which draws the current
  units.
- <a id="closest-area-rule"></a>**A country card's own outline is Natural Earth's** unless Natural Earth fails
  it (ruled 2026-09-26 by Jens Nordmark (@nordmarj)). Then it moves to the passing source closest to the
  published area (*the closest-area rule*).
  - A replacement may not be coarser than 4 card pixels between vertices.
  - <a id="island-rule"></a>It must draw every island that two other sources draw at 5 px or more (2026-09-27;
    *the island rule*).
  - <a id="outline-holds"></a>**Where no source passes, or the sources split along a sovereignty line, the card
    keeps Natural Earth's outline** (ruled 2026-09-26 by Jens Nordmark (@nordmarj); *the outline holds*).
  - **Single cards ruled** (each by Jens Nordmark (@nordmarj)): the Caribbean Netherlands takes GADM, Hong Kong
    the World Bank, Turkmenistan keeps Natural Earth (2026-09-27); Armenia keeps COD-AB, the island rule not
    applied to it, fill following the ground (2026-10-11); the Republic of the Congo takes the World Bank's
    outline (2026-10-27); Fiji takes Overture's and Spain geoBoundaries', Natural Earth lying 1 to 3 km off Fiji's main
    islands and drawing Ceuta at twice its size (2026-12-28); Saint Kitts and Nevis takes geoBoundaries', the coast that
    fits its parishes, which Overture draws (2027-01-01).
  - **A country's outline gains the islands that only its units have** (ruled 2026-12-28 by Jens Nordmark
    (@nordmarj)): the Marshall Islands, Kiribati, Seychelles, the Solomon Islands, Taiwan and, since 2027-01-01, Papua
    New Guinea, listed in `outline_island_countries.tsv`.
  - **On its neighbours' maps a country is drawn from its own card's outline** where that touches no other country,
    for the countries `neighbour_outlines.tsv` lists (2026-12-28).
- **Where a country's card and its subdivisions come from different datasets, their edges are left as drawn**
  (ruled 2026-11-16, accepted 2026-11-17 by Jens Nordmark (@nordmarj)).
- **Reorganised units** (each ruled by Jens Nordmark (@nordmarj)):
  - Angola: the 21 provinces, from the World Bank (2026-10-20).
  - The Republic of the Congo: from Overture, with its three new departments cut out by COD-AB's districts as
    the laws list them (2026-10-20).
  - Guinea: Siguiri and Beyla carved out of GADM's prefectures (2026-10-20). Beyla takes Kouankan (2026-10-21).
  - Oman: from Overture (2026-10-20).
  - Bosnia and Herzegovina: its two entities, the Brčko District and the ten cantons, from Overture (2026-12-28).
  - Kiribati: from Overture (2026-11-11).
  - Malta: from Overture, Mġarr gaining its card (2026-11-16).
  - Palestine: its 16 governorates (2026-11-16).
  - Egypt keeps GADM's governorates, Luxor taking the 2009 law's ground (2026-10-20).
  - Uganda keeps its four regions (2026-11-16).
  - Madagascar: its 24 current regions, from Overture (2026-09-16).
  - South Sudan (with Greater Pibor and Ruweng), Timor-Leste (with Atauro, the 14th municipality) and French
    Guiana's three arrondissements (with Saint-Georges, of 2022): from Overture, the one dataset that draws the
    current units (2026-10-03).
  - China's 31 mainland province-level units: from Overture, so that the prefecture-level units fit them exactly
    (2026-12-23).
  - Iraq's Halabja Governorate: the ground Law No. 7 of 2025 gives it, Overture's Halabja county with Bamo
    subdistrict and the Sirwan valley, one contiguous territory (ruled 2026-10-03 by Jens Nordmark
    (@nordmarj)).
- <a id="other-area"></a>**A governed unit off the tier a country is drawn at takes a third level, "an area
  within a country"** (ruled 2026-11-16 by Jens Nordmark (@nordmarj)). The West Bank and Gaza are examples. It
  is drawn without the subdivisions inside it, as a country card is.
  - Abyei is an area card whose status and note name both claims, Sudan's and South Sudan's. It is filed under
    Sudan, on whose map it lies, and its ground is filled as far as the dashed line
    drawn for the claim. Nevis, which has a legislature and an administration of its own, is an area card
    beside its five parish cards (ruled 2026-12-29 by Jens Nordmark (@nordmarj)).
  - Germany's regional bodies above its districts are area cards, all on one map of the whole country, so that its
    second level is left to the districts (ruled 2026-12-31 by Jens Nordmark (@nordmarj)): Bavaria's seven districts
    (*Bezirke*), the Palatinate, Westphalia-Lippe and the Rhineland, each drawn from the rural districts and cities it
    holds. The Rhineland's note says that it is only the north of the historical one.
  - Area cards that lie together in one part of a country are drawn on a map of that part, and their tap cards ask
    there, among the areas on it: England's 48 ceremonial counties, on one map of England (ruled 2026-12-29 by Jens
    Nordmark (@nordmarj)). `other_area_parts.tsv` lists the parts.
  - Spain's eleven islands with a council of their own (seven *cabildos*, four *consells*) are area cards beside the
    provinces they lie in: the seven Canary Islands ask on one map, the four Balearic Islands on another (ruled
    2026-12-31 by Jens Nordmark (@nordmarj)).
  - An area card has a tap card only where other area cards share its map, since a card must offer a wrong answer.
    Easter Island, the Val d'Aran and Alsace have none, for nothing like them lies beside them (ruled 2026-12-31 by
    Jens Nordmark (@nordmarj)).
  - Easter Island's map shows the main island, and its note names Salas y Gómez (ruled 2026-12-31 by Jens Nordmark
    (@nordmarj)).
  - Such a card's category is the term the law uses for the unit: `island`, `special territory`, `singular territorial
    entity`, `european collectivity`, `higher communal association` (ruled 2026-12-31 by Jens Nordmark (@nordmarj)).
  - <a id="area-card-grey"></a>On the maps of areas that are joined from smaller units, the rest of the country is
    grey, so that it does not look like one more answer (ruled 2026-12-31 by Jens Nordmark (@nordmarj)). A strip that
    no unit holds, between two datasets' outlines, is grey where it touches the rest of the country or another
    country, and has the country's own colour where it touches only the area cards and the sea (ruled 2026-12-31 by
    Jens Nordmark (@nordmarj)).
- <a id="second-level"></a>**A country whose second tier is region-like gets cards for that tier too, a fourth
  level, "a second-level subdivision"** (ruled 2026-12-08 by Jens Nordmark (@nordmarj)). Region-like means a
  statutory tier with a government or an identity of its own, under a first tier of a few large regions.
  Belgium's ten provinces are the first.
  - Seventeen countries have such cards, 1,309 in all: Bangladesh 64, Belgium 10, Bosnia and Herzegovina 10, China
    332, Côte d'Ivoire 31, Fiji 14, France 96, Italy 109, Morocco 75, Nepal 77, Peru 194, the Philippines 82, Rwanda
    30, South Africa 52, Spain 43, Sri Lanka 25 and the United Kingdom 65.
  - `second_level_units.tsv` lists the tier's cards, one row each: the card's ISO 3166-2 code, the dataset and
    level that draw it, and the first-level card it lies in.
  - The first-level cards stay beside the new ones.
  - Ground that no unit of the tier holds is a grey gap on the tier's maps, and a tap on it is a miss. The
    Brussels-Capital Region belongs to no province, so it stays a first-level card only.
  - A strip that no unit holds only because two datasets' outlines differ is no such gap: it is drawn in the country's
    own colour (ruled 2026-12-28 by Jens Nordmark (@nordmarj)). The strip of Greater Lomé towards Ghana is drawn so
    too (ruled 2026-12-29 by Jens Nordmark (@nordmarj)).
  - A second-tier unit that is a first-level card under another code gets no second card, judged by ground and never
    by name; it is a gap with a heavy edge (ruled 2026-12-09 by Jens Nordmark (@nordmarj)). Madrid's province is an
    example.
  - Where every unit of the tier lies in one first-level unit, the tier's maps draw the borders between
    first-level units heavier, at three times the weight of the tier's own (ruled 2026-12-09 by Jens Nordmark
    (@nordmarj)): on the main map, in the detail panel and on the tap card's map. The edge of a gap is heavy
    too where the gap is a first-level unit of its own, such as the Brussels-Capital Region;
    `second_level_gaps.tsv` lists those gaps. There is still no tint of the parent unit.
  - A country so large that its units are specks on its whole map has the tier's map cards drawn in a few fixed
    parts, each of whole first-level units (ruled 2026-12-26 and 2026-12-27 by Jens Nordmark (@nordmarj)): China in
    seven, Italy in its five statistical areas, the Philippines and Morocco in four each. Peru is drawn in four, north,
    centre, south and east, and the United Kingdom by constituent country (ruled 2026-12-29 by Jens Nordmark
    (@nordmarj)). `second_level_parts.tsv` lists the parts. A part's map shows all its units' land, and the tap card
    keeps the whole country.
  - Where a new card's name collides with another card's, the derived qualifiers stand: `Luxembourg (Belgium)`
    beside `Luxembourg (country)`, `Limburg (Belgium)` beside `Limburg (Netherlands)`.
  - France's tier is its 96 metropolitan departments (ruled 2026-12-09 by Jens Nordmark (@nordmarj)). Paris is a
    `collectivity with special status`, keyed `FR-75C`. Rhône is one card, the Lyon Metropolis included. Corse-du-Sud,
    Haute-Corse, Bas-Rhin and Haut-Rhin have no council of their own, and their notes say so.
  - Spain's tier is the 43 provinces that are not a whole autonomous community (ruled 2026-12-09 by Jens Nordmark
    (@nordmarj)). The seven communities of a single province, Ceuta and Melilla are grey gaps with a heavy edge. A
    bilingual province's name is written in each language's own form, the region's language first.
  - Bosnia and Herzegovina's tier is the ten cantons of the Federation (ruled 2026-12-14 by Jens Nordmark
    (@nordmarj)). They are keyed `BA-01` to `BA-10`, the codes ISO 3166-2 gave them from 2007 to 2015, whose numbers
    are the cantons' official ones. Republika Srpska and the Brčko District hold no canton and are grey gaps.
  - A canton's native name is written in two forms, in the order of its own law's languages:
    `Tuzlanski kanton / Tuzlanska županija`. Canton 10's is its own name, `Hercegbosanska županija / Кантон 10`,
    though a court struck the name down; its note says so (ruled 2026-12-14 by Jens Nordmark (@nordmarj)).
  - West Herzegovina and Canton 10 show the flag and arms they use, though a court found both unconstitutional in
    1998; each card's note says so (ruled 2026-12-14 by Jens Nordmark (@nordmarj)).
  - Italy's tier is its 109 provinces, metropolitan cities, free municipal consortia and autonomous provinces
    (ruled 2026-12-14 by Jens Nordmark (@nordmarj)). The Aosta Valley has none and is a grey gap. The region cards
    are drawn from Overture too, so that the provinces fit them exactly. Sulcis Iglesiente is keyed `IT-SU`, the
    State's letters since 2026, though the register still gives `IT-SU` to South Sardinia, abolished in 2025.
  - An Italian province with more than one capital names them all, `Barletta / Andria / Trani`; its note says where
    the government sits (ruled 2026-12-15 by Jens Nordmark (@nordmarj)). Sardinia's provinces list Sardinian, and
    Udine's, Pordenone's and Gorizia's Friulian, in `otherLanguages`, as their region cards do (ruled 2026-12-14 by
    Jens Nordmark (@nordmarj)).
  - A province's gonfalone, its upright ceremonial standard, is shown as a second flag wherever there is a file, and
    as the only flag where there is no other (ruled 2026-12-14 by Jens Nordmark (@nordmarj)). Symbols proven only for
    the province a unit replaced, on the same ground, are kept, and the note says so (ruled 2026-12-15 by Jens
    Nordmark (@nordmarj)).
  - The Philippines' tier is its 82 provinces (ruled 2026-12-15 by Jens Nordmark (@nordmarj)). A city that the Local
    Government Code of 1991 makes independent of its province gets no card and is no part of the province: it is a
    grey gap with an ordinary border, as is Bangsamoro's Special Geographic Area. Metro Manila holds no province and
    is a grey gap with a heavy edge. Basilan is drawn whole, Isabela City with it.
  - Apayao, Sulu and Basilan take their capitals in law, Kabugao, Jolo and Lamitan; the working seat is in the note
    (ruled 2026-12-15 by Jens Nordmark (@nordmarj)).
  - A province's native name is the title of its Tagalog Wikipedia article: a Filipino form on seven (Kabite,
    Silangang Samar, ...), the official name on the rest (ruled 2026-12-17 by Jens Nordmark (@nordmarj)).
  - English Wikipedia's list of the provinces' current flags counts as a compiler's listing; a flag that ships
    proves the seal it carries; a seal that rings the province's name is masked (ruled 2026-12-15 by Jens Nordmark
    (@nordmarj)).
  - Bangladesh's tier is its 64 districts (ruled 2026-12-15 by Jens Nordmark (@nordmarj)). Saint Martin's Island and
    Bhasan Char are added from Overture to Cox's Bazar and Noakhali. The three hill districts are named in the
    official form, `X পার্বত্য জেলা`, with the category `hill district`. No district shows an emblem: the councils'
    common design has no terms and no source naming who adopted it.
  - Morocco's tier is its 75 provinces and prefectures (ruled 2026-12-15 by Jens Nordmark (@nordmarj)). The four
    provinces in Western Sahara get cards beside the Western Sahara cards of the same ground, the shared names
    qualified `(Morocco)` and `(Western Sahara)`; Boujdour is a claiming unit, as its Western Sahara card is. Aousserd
    and Oued Ed-Dahab, with a large part east of the wall, say in their notes that Morocco holds them west of it and
    the Sahrawi Arab Democratic Republic east of it (ruled 2026-12-16 by Jens Nordmark (@nordmarj)).
  - A Moroccan province's native name is Arabic and Tifinagh, as on the region cards: the Arabic its own Arabic
    article's title, the Tifinagh English Wikipedia's, written as the source writes it (ruled 2026-12-15 by Jens
    Nordmark (@nordmarj)). A prefecture with no English article is named `X Prefecture`. Where only the capital
    has a Tifinagh half, the card's language still names both, Arabic and Standard Moroccan Amazigh, as the
    language rule says (ruled 2026-12-17 by Jens Nordmark (@nordmarj)).
  - No Moroccan province shows a flag. Arms ship only where they match the government's page of the units' arms,
    archived in 2004, which counts as use (ruled 2026-12-15 by Jens Nordmark (@nordmarj)).
  - Côte d'Ivoire's tier is its 31 regions, each with an elected council (ruled 2026-12-15 by Jens Nordmark
    (@nordmarj)). ISO 3166-2 dropped the regions' codes in 2015, so they are keyed provisionally `CI-R03` to
    `CI-R33`, by the numbers of OCHA's codes. Abidjan and Yamoussoukro hold no region and are grey gaps with a
    heavy edge. The district cards stay, though a decree of 2026-01-07 abolished the districts; their notes say so.
  - An Ivorian region's native name carries the type word only where its English title does: `Région de la Nawa`,
    but `Gbêkê` (ruled 2026-12-19 by Jens Nordmark (@nordmarj)).
  - South Africa's tier is its 52 district and metropolitan municipalities, each with an elected council, keyed
    on the Municipal Demarcation Board's codes (`ZA-DC21`, `ZA-ETH`) and drawn from the Board's lines (ruled
    2026-12-21 by Jens Nordmark (@nordmarj)). A native name is written in the province's languages only where a
    source writes it. A council that sits outside its district gives the district its capital, with a note. The
    country plans to reform its local government, so the tier is checked again before each release. Where a name
    collides, a metropolitan municipality is qualified `municipality` and a district municipality `district`.
  - South African names (ruled 2026-12-22 by Jens Nordmark (@nordmarj)): a title its source writes with a small first
    letter is written so (`eThekwini Metropolitan Municipality`); a card with no sourced form in its province's
    languages takes its English name as its native name; Limpopo's districts take the titles of the Northern Sotho
    Wikipedia; `otherLanguages` is the province card's.
    A native name comes from an official document where one writes it. One found only joined to "and", "at" or "under"
    is given in its plain form. An uncited name in an English article is taken only where its type word is the one
    official documents use. The type word opening a native name takes a capital (`UMasipala weSithili wase-Amathole`)
    (ruled 2026-12-27 by Jens Nordmark (@nordmarj)).
  - South African capitals (ruled 2026-12-22 by Jens Nordmark (@nordmarj)): a seat renamed by law whose English article
    keeps the old title gives the official name as its native name (Mafikeng, `Mahikeng`); a Zulu half is written as
    the Zulu page writes it (`ITheku`); Cape Town's native name is `Kaapstad / iKapa`.
  - Hong Kong's 18 districts and Niue's 14 villages are first-level cards, each with a council of its own (ruled
    2026-12-21 by Jens Nordmark (@nordmarj)). Hong Kong's are keyed on GADM's identifiers, its names written in
    Traditional Chinese with 區, and a district's capital is its District Office's locality; Niue's are keyed on
    provisional letters (`NU-AN`), no source giving a code. Monaco's wards are planning areas with no council and
    get no cards. Alofi North and Alofi South take their English names as native names, no source writing Niuean ones,
    and Islands District's capital is Central, where its District Office sits, with a note (ruled 2026-12-22 by Jens Nordmark (@nordmarj)).
  - Fiji's tier is its 14 provinces, each with a provincial council, which its note says is the iTaukei's; Rotuma,
    outside the provinces, is a gap (ruled 2026-12-15 by Jens Nordmark (@nordmarj)).
  - A Fijian province's capital is the town of its provincial council's office, named only where two sources agree
    (ruled 2026-12-18 by Jens Nordmark (@nordmarj)); where the office stands in a village beside a town, the card
    names it by the place the sources name it by, Lomanikoro for Rewa and Savusavu for Cakaudrove (ruled 2026-12-21
    by Jens Nordmark (@nordmarj)). Ba, Bua and Namosi have none until two sources agree. A capital's Hindi half is
    taken only from the capital's own Hindi Wikipedia page (ruled 2026-12-21 by Jens Nordmark (@nordmarj)).
  - Sri Lanka's first level is its nine provinces, each with a provincial council, and its 25 districts are the
    second; ISO 3166-2 codes both (ruled 2026-12-29 by Jens Nordmark (@nordmarj)). A province is drawn as
    its districts taken as one, so the two levels share every line.
  - Nepal's tier is its 77 districts, on one map, and Rwanda's its 30 districts (both ruled 2026-12-29 by Jens
    Nordmark (@nordmarj)).
  - Peru's tier is its 194 provinces, each with an elected council (ruled 2026-12-29 by Jens Nordmark (@nordmarj)).
    The Province of Lima and Callao are first-level cards already and are gaps. The provinces and the first-level
    cards are both drawn from Overture, with the coastal islands it leaves out. Ferreñafe takes COD-AB's line. The
    part of Lake Titicaca that Overture draws as land of Anapia District is water, its islands kept.
  - The United Kingdom's tier is the 65 councils of Scotland, Wales and Northern Ireland (ruled 2026-12-29 by Jens
    Nordmark (@nordmarj)). England's councils are being reorganised and get no cards; its ceremonial counties are
    [area cards](#other-area).
  - China's tier is its prefecture-level units: 292 prefecture-level cities, 30 autonomous prefectures, 7
    prefectures and 3 leagues, drawn from Overture (ruled 2026-12-23 by Jens Nordmark (@nordmarj)). Sansha has no
    card, its ground being the Paracel Islands, Spratly Islands and Scarborough Shoal cards; Hainan's note names it.
    - The four municipalities hold no prefecture-level unit and are grey gaps with a heavy edge. Counties and cities
      run directly by a province or by Xinjiang are grey gaps. Pingtan is part of Fuzhou and Xiong'an of Baoding.
    - Ground is drawn in the unit that administers it: Jiagedaqi and Songling in Daxing'anling, an industrial park
      near Golmud in Lhasa (ruled 2026-12-24 by Jens Nordmark (@nordmarj)). A strip of the Altun Shan that Gansu and
      Qinghai both count is drawn in Jiuquan. The notes of Daxing'anling, Haixi and Jiuquan say so.
    - The Chinese name carries its type word. The minority language is written before it only where a stored
      source makes that language official there; the region's own law counts for all its units. In Xinjiang that
      language is Uyghur, and a prefecture's own language goes to `otherLanguages`, which otherwise follows the
      province's card. A seat whose name no source gives in the minority language is written in Chinese alone.
      A regulation under which the organs may use the two languages together or separately, with both scripts on seals and
      name plates, makes the language official (Diqing's Tibetan). A language official in speech only, or used beside
      Chinese as an addition, goes to `otherLanguages` (Dali's Bai) (ruled 2026-12-27 by Jens Nordmark (@nordmarj)).
- <a id="unit-no-dataset"></a>**A first-level unit that no dataset draws at its level is drawn from the units that
  make it up** (ruled 2026-12-29 by Jens Nordmark (@nordmarj)). Lefke District, separate from Güzelyurt since
  2016, is Overture's municipality of Lefke with the Erenköy exclave, and Güzelyurt is what is left. Greater Lomé
  is the prefectures of Golfe and Agoè-Nyivé, and the Maritime Region is drawn without them; its note says that
  ISO 3166-2 lists five regions. Rose Atoll, which the US Census Bureau counts beside American Samoa's districts, has a
  card as Swains Island has.
- <a id="repairs"></a>**Repairs are keyed on the defect, never on a region.** Each is guarded by a point from an
  independent source, and stops applying once the dataset is fixed. Examples:
  - Malta's MT-61/MT-63 swapped in geoBoundaries.
  - Spanish Wells' cays misfiled in GADM.
  - Perim moved to Ta'izz (2026-11-11).
  - Greenland's municipalities gain the islands geoBoundaries leaves out (2026-11-11).
  - The Halaib Triangle given to Red Sea Governorate (2026-11-12).
  - Ground Overture's new release left in no region given back (2026-10-27).
  - Isla de Perejil, held by nobody, cut out of Ceuta (2026-11-12).
  - Tanggula, Golmud's exclave, moved back from Nagqu to Haixi (2026-12-23).
  - Thirteen Chinese units cut to their province's ground, since Overture draws harbour and estuary water into them
    (2026-12-23).
  - Placencia Caye moved to Stann Creek, and the islet off Praia to Praia (2026-12-28).
  - 42 km² that GADM leaves out of Rwanda given back, to provinces and districts alike (2026-12-29).
  - The Swan Islands, which GADM files in Gracias a Dios, moved to the Bay Islands (2027-01-01).
- <a id="repair-undoes-defect"></a>**A repair undoes only its defect** (2026-09-07): a truncated name is extended
  to its full form as the dataset spells it, a misspelt type word corrected and nothing else, a separator made
  the column's own. Where another authority spells the name differently, that is a naming decision for
  `regions.tsv`, not for the repair.
- <a id="physical-feature"></a>**A physical feature is not a unit** (2026-09-07): a dataset's first-level row
  typed as one (GADM's water body, Lake Ohrid) gets no card, keyed on the type, never a name. A national park
  that tiles its country's territory (Northeast Greenland) is a unit and stays.
- **An atoll country's units are their region's whole area cut to the land** (the Maldives, the Marshall
  Islands; 2026-10-19).

<a id="level-0"></a>
### Which country cards exist

- **The set**: Natural Earth's countries, plus map units with an ISO code that the countries layer lacks, plus
  a few units with no ISO code.
- **The eight official Antarctic claims** (`XQ…`) and **the unclaimed land** (`XQN`, Marie Byrd Land) are cards,
  framed on Antarctica and drawn on no other card (2026-10-03, 2026-10-04).
- **Four de facto states are country cards**: Transnistria, Abkhazia, South Ossetia, and the Sahrawi Arab
  Democratic Republic (ruled 2026-10-07 by Jens Nordmark (@nordmarj)).
  - A claim counts as far as it exists on the ground, so the SADR is Western Sahara east of the wall.
  - They are drawn over the recognised state's unchanged cards.
- **`XAD` is both Sovereign Base Areas** (2026-09-14). **Baikonur and Guantánamo are drawn inside their lessors
  and as cards of their own** (ruled 2026-09-21 by Jens Nordmark (@nordmarj)).
- **Rockall (`XRK`) is an islet** whose sea is a 12-nm territorial sea, with no EEZ (2026-10-04). Its land, Peter
  I Island's and Serranilla Bank's come from Overture, because Natural Earth misplaces them (2026-10-11,
  2026-10-17).
- **Remote islands get a card wherever a dataset draws them** (2026-09-14).
- **An ISO code covering several Natural Earth units takes them all**: Svalbard and Jan Mayen (`SJM`) takes Jan
  Mayen, which Natural Earth files under Norway, as ISO 3166-1 and Marine Regions do.
- <a id="null-island"></a>**Null Island is an easter-egg card** (ruled 2026-11-19 by Jens Nordmark (@nordmarj)):
  Natural Earth's deliberate 1 m² polygon at 0°, 0° (Wikidata Q16896007), `XNI`, a `fictional island`, status
  `fictional place`, capital `-`; the map card only, tagged `WiF::feature::easter-egg`, with no continent tag.

<a id="water"></a>
### Water

- <a id="lake-rule"></a>**The lake rule (the world lake rule)** (ruled 2026-09-27 by Jens Nordmark (@nordmarj)).
  A lake that Natural Earth omits is added from Overture where all of these hold:
  - it covers at least 16 px on some card;
  - it is not salt, intermittent or seasonal water;
  - it is not river water;
  - it is not mostly sea.

  `added_lakes.tsv` lists each lake, chosen by geometry and kind, never by name. A named exception is
  excluded; Monaco's Baie de Saint-Laurent, Caño Tiburones and Timor-Leste's braided river bed are examples
  (2026-10-22, 2026-10-27, 2026-11-12). Rows added by a person cite their own ruling.
  A lake's shape is no exception (2026-12-25), but the Wan'an Reservoir, joined to its rivers in one polygon, is
  left out by name; the Étang de Thau and the Étang de Leucate are added by name (both ruled 2026-12-28 by
  Jens Nordmark (@nordmarj)).
- **An added lake is drawn by the ordinary lake rule on every card whose canvas shows it.**
- **An added lake replaces Natural Earth's copy of it** (ruled 2026-11-08 by Jens Nordmark (@nordmarj)). This
  applies to a Natural Earth lake that lies at least 25% inside the added one. Where the replaced lake lies in two
  countries, each takes the part inside its own outline (Shuifeng Reservoir, between China and North Korea; ruled
  2026-12-24 by Jens Nordmark (@nordmarj)).
- **Two of Overture's outlines that share at least 90% of their joint ground are one lake** (ruled 2026-12-30 by Jens
  Nordmark (@nordmarj); Rutland Water, Lake Cohoha).
- **A border that crosses a lake is drawn like any other border** (2026-11-08).
- **Overture's water replaces Natural Earth's lakes in the detail panel of the cards `panel_water.tsv` lists**
  (ruled 2026-09-26 by Jens Nordmark (@nordmarj)).
- <a id="subdivision-water"></a>**A subdivision loses the water its country's card tints**, only for the cards
  `subdivision_water.tsv` lists (ruled 2026-09-27 by Jens Nordmark (@nordmarj)). A row below the default size
  floor names its own ruling. A sea loch that its dataset draws as land and its country's card as sea is cut the same way:
  Strangford Lough and three in Scotland (ruled 2026-12-29 by Jens Nordmark (@nordmarj)).
  The water is the sea zone as well as internal waters. The Marano, Grado and two Po delta lagoons and the
  lower Yangtze are cut, below the floor where need be; the Qiantang stays land (ruled 2026-12-28 by Jens Nordmark
  (@nordmarj)).
- **Sea zones**:
  - <a id="internal-waters-rule"></a>**Internal waters are tinted like the zone** (2026-09-25; *the
    internal-waters rule*).
  - **A zone hole within 12 nm of the land is internal water**, for the countries `zone_hole_countries.tsv`
    lists (2026-11-12).
  - **An unclaimed EEZ zone goes to the card whose land lies at least 90% within 30 km of it.** It is never
    assigned by the sovereign field.
  - **An island's zone is tinted on its sovereign's card only where the island is on the main map or in the
    detail panel** (2026-10-13, 2026-10-16).
  - <a id="subdivision-zones"></a>**A subdivision card tints its nation's whole sea zones or none**, never a
    share of them. The one listed exception is Oecusse (`TL-OE`), whose own outlying zone is tinted on its card
    (ruled 2026-10-16 by Jens Nordmark (@nordmarj)).
  - <a id="tint-background"></a>**The tint is never a background colour**: where the tinted waters take more than
    70% of the main map's edge, the main map is drawn without the tint (ruled 2026-12-19 by Jens Nordmark
    (@nordmarj)). The zone's outline is then hardly seen, and the tint shows nothing. `sea_tint_cards.tsv` lists the
    cards. The maritime borders stay.
  - <a id="zone-borders"></a>**Every sea zone has its maritime border on every map**, also the 14 that no country
    card holds: Hawaii, Alaska, the Azores, Madeira, the Canary Islands, the Galápagos, the Andaman and Nicobar
    Islands, Easter Island, Trindade, the Prince Edward Islands, Macquarie Island, Oecusse, and the Serrana and
    Quitasueño banks (ruled 2026-12-27 by Jens Nordmark (@nordmarj)). Their tint is unchanged; a card that tints one
    draws its outline with the tint. `zone_border_maps.tsv` lists the maps they add a line to.
  - **The coast that the sea-zone file draws of its own is not shown** (ruled 2026-12-28 by Jens Nordmark
    (@nordmarj)): it stood as pale specks and edges along the shore. The maritime borders and the outlines of real
    reefs stay. `zone_coast_maps.tsv` lists the maps, and `zone_reefs.tsv` the reefs.
- **A contested or joint sea is tinted on the card that holds it**, as on land (ruled 2026-11-12 by Jens
  Nordmark (@nordmarj)). `disputed_seas.tsv` names each zone's holder. Where no one state holds it (the South
  China Sea), no card tints it.
- **Rivers are drawn only in the deeper detail panels** (2026-10-17).

<a id="ice-shelves"></a>
### Antarctica's ice shelves

Ruled 2026-10-13 by Jens Nordmark (@nordmarj). **Natural Earth's Antarctic ice shelves are land, drawn lighter.**

- A frame centred near a pole is drawn on the pole, the same way up every time.
- A box spanning every longitude holds every longitude.
- **Framing counts grounded land only**: a remote island's distance is measured to land without the shelves.
- `ice_shelf_cards.tsv` lists the cards that draw them.

<a id="framing"></a>
### Framing

- **A card framed on its own region frames every significant part within 2,000 km** (approved 2026-10-06 by
  Jens Nordmark (@nordmarj)). A part the frame would cut is brought in, or left out entirely, but never cut
  (2026-10-13).
- <a id="overseas"></a>**A subdivision counts as overseas only beyond 400 km of its parent's mainland** (ruled
  2026-10-11 by Jens Nordmark (@nordmarj)).
  - Prince Edward Island, Ceuta and Kaliningrad are framed on their country.
  - The Canaries, the Azores and Hawaii are framed on themselves.
- **A claiming unit is framed on its state's outline together with the ground it claims** (Sevastopol,
  Famagusta).
- <a id="held-ground"></a>**A card is framed on the ground it holds** (ruled 2026-10-22 by Jens Nordmark
  (@nordmarj)). A part of its land at least half inside an area another state holds is left out of its framing,
  but is still drawn and hatched. The exception is a card where such parts are half its land or more.
- <a id="frame-growth"></a>**The canvas growth counts the card's own region** (ruled 2026-11-29 by Jens Nordmark
  (@nordmarj); the cards `frame_growth_cards.tsv` lists). A canvas grows until land fills 5% of it. On the listed
  cards the card's own region counts toward that 5%, not only the land around it, so the cards of one frame share
  one canvas: GD-01 at 68 km instead of 445, Fiji's divisions at 673 km instead of 6,000.
- `outlying_cards.tsv` lists the cards the rules on outlying parts change.
- **A country's own regions have the country's colour on every card that shows them**, one framed on itself included
  (ruled 2026-12-28 by Jens Nordmark (@nordmarj); the cards `own_region_cards.tsv` lists).
- <a id="pale-rim"></a>**A card's own pale rim is left out** (ruled 2026-12-31 by Jens Nordmark (@nordmarj)). Where
  the country's outline is a coarser copy of the card's own coast, the strip between the two showed as a pale rim
  round the island. It is not drawn on the cards that the column `rim` of `gap_ground_cards.tsv` lists: the countries
  of the widest rims, and England's ceremonial counties. Other coasts keep theirs.

<a id="panels"></a>
### Locator, detail panel and frames

- **Every card is offered both panels** (ruled 2026-10-16 by Jens Nordmark (@nordmarj)).
  - **The locator is drawn on every card**, in a neutral style.
  - A tap card whose own map has no locator borrows the one on its country's other tap cards (ruled 2027-01-01 by Jens
    Nordmark (@nordmarj)).
  - **The detail panel is offered to a region under 10,000 px² of visible land.** It is not drawn where it would
    not show the region closer than the map does.
  - **Empty detail panels are kept.**
- **The locator's dot marks the region's largest landmass**, or each landmass where there are at most three,
  and never a centroid that falls outside the region (2026-10-13).
- **A region whose land would take more than 5% of the 12,000 km locator gets a wider one**, up to 18,000 km.
- <a id="panel-frames"></a>**Each view outlines the next closer one** (ruled 2026-11-01 by Jens Nordmark
  (@nordmarj)).
  - The frame is a 1.5 px dark-red rectangle.
  - No frame is drawn under 8 px; a large frame is drawn however large.
  - A detail frame drawn replaces the main map's ring.
  - A detail frame reaching past the main map is cut at its edge, for the cards `frame_clip_cards.tsv` lists
    (2026-11-12).
- <a id="part-rings"></a>**Small parts the main map's mark leaves out are ringed** (ruled 2026-11-29 by Jens
  Nordmark (@nordmarj); the cards `part_ring_cards.tsv` lists).
  - The region's land is grouped, parts within 60 px of each other in one group.
  - A group too small to read whose centre neither the drawn detail frame nor the card's ring covers gets a ring
    of its own, sized and capped as the card's ring: Fernando de Noronha on Brazil, the Tuamotus on French
    Polynesia.
  - The rings are drawn over the map, never into its base.
  - A ring is whole and stands apart from the others, or is not drawn (ruled 2026-12-28 by Jens Nordmark (@nordmarj);
    this replaces the ruling of 2026-12-17 that left a ring cut by the map's edge). One that the edge would cut, or
    that crosses another, is moved, tightened or split in at most four. Where none of these fits, the part goes
    unringed: Ulleungdo, Tokelau, the Kermadec Islands.
- **Natural Earth's Pacific Groupings are not drawn** (2026-11-01).
- <a id="panel-rings"></a>**The detail panel's rings** (ruled 2026-10-17 by Jens Nordmark (@nordmarj); the
  cards `panel_ring_cards.tsv` lists):
  - **An island in the card's own lake is ringed only where its ring fits in the lake's open water.**
  - **A small part is ringed only where it lies further than one ring-width from a readable part.**
  - **Rings that would overlap are merged into one.**
- <a id="panel-zoom"></a>**A near-empty detail panel takes a floor of its own** (ruled 2026-10-16, 2026-10-20 by
  Jens Nordmark (@nordmarj); the cards `panel_zoom.tsv` lists).
  - **The floor.** A region under 45 px takes the widest floor of 30/20/15/10/7.5/5/3/2 km that gives it about
    60 px while keeping the whole region.
  - **The 45 px test measures the region's largest part**, not its whole span (ruled 2026-11-29 by Jens Nordmark
    (@nordmarj)). A small island with a far islet passed on its whole span.
  - **Overture's coast.** An `overture` row draws the panel from Overture's land, divided among the units by
    their polygons. Land within 400 m of a unit is that unit's; land further from every unit is nobody's.
  - **Reefs.** A reef is the card's only where it touches the card's land and no other land. Land that is
    nobody's but lies on the card's own atoll is the card's; an atoll is found by geometry alone.
  - **Island panels.** An island panel whose dataset coast is coarse or stale takes Overture's coast (ruled
    2026-11-07 by Jens Nordmark (@nordmarj)).
- **A bank, under 1 km² of land with no other land within 25 km, draws its reef in the detail panel**
  (2026-10-13).

---

<a id="disputed"></a>
## 16. Disputed areas and claims

Ruled 2026-10-08 by Jens Nordmark (@nordmarj), with later rulings marked. `disputed_areas.tsv` records who holds
and who claims each area. `disputed_units.tsv` lists the subdivisions that claim one. `disputed_cards.tsv` lists
the cards that draw a dispute.

<a id="fill-follows-ground"></a>
- **Fill follows the ground, and border lines follow international recognition.**
  - Whoever holds an area fills it, an annexation few recognise included (Crimea by Russia, the Golan by
    Israel).
  - Every card draws the most recognised border lines on top: the World Bank's official boundaries, and the
    line on the ground dashed where no border is recognised (the Line of Control, the Moroccan wall).
- **How an area is drawn**:
  - The holder's card draws it in its fill, hatched.
  - The other claimants' cards draw it as claimed ground.
  - Where no claimant holds it, it is drawn neutral.
  - Where no one claims it (Bir Tawil), nothing is drawn.
  - An area too small to show meaningfully (under 150 px²) is left out, or drawn as an outline alone.
- **Who holds each area is researched case by case.** Natural Earth's note is a lead, never copied.
- **A card claimed in its entirety by another state is never hatched on its own card.** Taiwan, Kosovo and the
  de facto states are examples; the claim goes in `note`. The claimants' cards still show it.
- **A subdivision card is hatched only where it is itself the claimant's unit for the area** (Quneitra for the
  Golan). A Chinese prefecture-level unit is one only for ground Overture draws inside it: Demchok for Ngari, Bhutan's
  northwest valleys for Shigatse and Shannan, the Chumbi salient for Shigatse (ruled 2026-12-24 by Jens Nordmark
  (@nordmarj)). The claims it leaves out go in `note`: Arunachal Pradesh, Kinmen and Matsu (2026-12-23).
- **A claimant's subdivision gets a card under the claimant**, its `note` explaining the status: Russia's six
  under GOST 7.67-2024's codes (`RU-KRY`, `RU-SVS`, `RU-DON`, `RU-LUG`, `RU-ZAP`, `RU-HRS`), Taiwan Province
  under ISO 3166-2's `CN-TW`, Guayana Esequiba under a minted `VE-GE` (ruled 2026-10-08 by Jens Nordmark
  (@nordmarj)). Each is drawn as the ground it claims: the Ukrainian card's ground, Taiwan less Kinmen and
  Matsu, Natural Earth's Guayana Esequiba.
  - The four oblasts annexed in 2022 are Russia's claim, not under its control: Ukraine's ground, drawn as
    claimed on Russia's cards (ruled 2026-10-22 by Jens Nordmark (@nordmarj)).
  - Their cards show the symbols the Russian-installed administrations adopted.
- **Palestine holds Gaza and the West Bank**, with no stated claimant. Jerusalem and Bethlehem governorates are
  the claiming units for East Jerusalem, and for Gilo and Har Homa (ruled 2026-11-16 by Jens Nordmark
  (@nordmarj)). **Palestine has no sovereign** (ruled 2026-11-08 by Jens Nordmark (@nordmarj)). Its occupation goes in `note`. **Nor has the Siachen Glacier a sovereign** ([the Siachen ruling](#siachen-ruling), 2026-11-22).
- <a id="overture-parts"></a>**A disputed area Natural Earth's layer lacks is a part of an Overture region**
  (accepted 2026-10-22 by Jens Nordmark (@nordmarj)): the one detached part of the region, named by its ISO
  3166-2 code, that covers the villages' GeoNames points. The four Armenia-Azerbaijan exclaves are drawn so:
  the Qazax exclaves and Karki as claimed by Azerbaijan, not held; Artsvashen given back to Gadabay District,
  which holds it.
- **Settled or not drawn**: South Korea's constitutional claim to the whole peninsula is not drawn. Swains Island
  is settled. Israel as a whole, the Latrun and Jerusalem no man's lands, Mount Scopus and Rockall are drawn as
  no one's claim. The UNDOF zone is Syria's claimed-not-held ground.
- <a id="line-weight"></a>**A border line is weighted by where it runs** (ruled 2026-11-16 by Jens Nordmark
  (@nordmarj)).
  - A piece within 2.5 px of the card's own country (its region, its siblings, the parent gap and the ground it
    claims) keeps the strong style.
  - Elsewhere it is drawn light: 0.9 px, grey, dashed.

---

<a id="defunct"></a>
## 17. Defunct units

Ruled 2026-10-03 by Jens Nordmark (@nordmarj).

- **A unit that a boundary dataset still draws, but that no longer exists as drawn, moves to `defunct.tsv`.**
  Its whole row is kept, with the reason, its successors and the source.
- **A defunct unit's map is rendered, but it is not part of the deck.** Its media is stored apart, so a later
  unit given the same code cannot collide with it.
- **Not defunct: a tier that is no longer administrative but is still the reference first-level division, with
  no successor at its level.** It stays, with a `note`. Libya's 22 shabiyat and Iceland's regions are examples.
- <a id="northern-cyprus-rule"></a>**The Northern Cyprus rule** (2026-10-03, by Jens Nordmark (@nordmarj)). A
  unit that a later reorganisation redrew keeps its card, drawn as before. It carries a `note`, and its stale
  flag stays open until a dataset draws the new units. Botswana's seven districts are an example (2026-10-28).
- **Kept with a `note`** (ruled 2026-10-28 by Jens Nordmark (@nordmarj)):
  - Saint-Barthélemy's two traditional parishes.
  - Haa Dhaalu.
  - A card whose unit governs a second atoll (Kili with Bikini).

---

<a id="tags"></a>
## 18. Continents and tags

<a id="m49"></a>
### Continents: UN M49

Ruled 2026-10-29 by Jens Nordmark (@nordmarj).

- **The continent and region come from UN M49**, never from Natural Earth's continent field. Tags are nested:
  `WiF::continent::africa::western-africa`.
  - The region is M49's intermediate region where it has one, else its sub-region.
  - The Americas are split into North and South.
- **A card M49 does not list takes a row in `m49_placements.tsv`.** It is placed by the M49 country its ground
  lies in. It is placed by its M49 region instead wherever naming a country would read as a claim (Kosovo,
  Taiwan, the de facto states).
- **A subdivision takes its country's placement, unless it lies on another continent.** Those subdivisions are
  listed in `m49_subdivisions.tsv`: Asian Russia (`asia::northern-asia`, a project region), Hawaii, Indonesia's
  Papua provinces, Sinai, Turkey's European provinces, the Canaries, Ceuta, Melilla, San Andrés and Easter Island
  (Polynesia; ruled 2026-12-31 by Jens Nordmark (@nordmarj)).
- **No second regional scheme is added** (the Sahel, the Levant).

<a id="tag-rules"></a>
### Tags

Each ruled by Jens Nordmark (@nordmarj). Tags are derived from the code, never hand-written per card.

- **Level** (2026-11-09; third level 2026-11-16; fourth level 2026-12-08): `WiF::level::country-or-territory`,
  `WiF::level::subdivision`, `WiF::level::other-area`, `WiF::level::second-level-subdivision`.
- **Region** (2026-12-08): a second-level card is also tagged under its first-level unit,
  `WiF::country::Belgium::Flemish_Region`, and that unit's own card gains the same tag, so one search finds a
  region with its provinces.
- **Country** (2026-11-08): the country card's name, nested, with accents folded:
  `WiF::country::Sao_Tome_and_Principe`. A dependency's subdivisions carry the sovereign's tag too. Palestine
  has none, having no sovereign (2026-11-08), nor has the Siachen Glacier (2026-11-22).
- **Type** (2026-10-29): every card carries one, a country card its polity type:
  `WiF::region-type::sovereign-state`.
- **Nested only**, with no flat tags beside them (2026-11-09).
- <a id="feature-tags"></a>**Feature tags** (2026-11-09), each held by code:
  - `eponymous`: the capital is named like the place, ignoring a qualifier, the category's words, `of`, `the`
    and `city`.
  - `sovereign-base-area`.
  - `unrecognised-claim`.
  - `limited-recognition`.
  - `claimed-by-another-state`.
  - `enclave`: the three countries Wikidata calls enclaves.
  - `split-capital`.
  - `landlocked` and `doubly-landlocked`: from English Wikipedia's list, recorded in `landlocked.tsv`.
  - `un-non-self-governing`: the current entries of the UN list, from English Wikipedia's list, recorded in
    `un_nsgt.tsv`.
- **Not taken**:
  - a local-tier tag (2026-11-16): the lowest local tier is region-sized in some countries and parish-sized in
    others;
  - an `occupied` tag;
  - geosiwk's `BannerOfArms` and `Identical` tags.

---

<a id="sources"></a>
## 19. Sources and citing

- **Every value cites its sources in `#why`.**
  - A Wikipedia or Wiktionary page is cited at the revision read: `wiki:en:<pageid>@<revid>`.
  - Any other web page is cited as a stored snapshot: `web:<sha16>`.
  - A quote is copied exactly from the source, in the source's own language; a translation follows it in brackets, marked
    as such by standing outside the quotation (ruled 2026-12-25 by Jens Nordmark (@nordmarj)).
- **Pages are found from ids, never from a name search.** A page's code is never read off its title.
- **robots.txt is obeyed.** A published API used under its own etiquette is allowed where robots.txt bars
  crawling (ruled 2026-11-01 by Jens Nordmark (@nordmarj)).
- **Flags of the World, Heraldry of the World and Vexilla Mundi are one compiler's evidence, not an authority.**
  - They are joined to a region on codes, never on a page's name.
  - About its own unit, a compiler's page is stronger than a sentence about a whole country. It does not
    outrank a law, a government's own page or the region's own article.
  - <a id="fotw-joins"></a>**A FOTW page joins a region in this order** (2026-09-26): Wikidata's P3089, then
    the region's own Wikipedia page citing it, then an ISO code in the page's text, then a reader's link in
    `fotw_links.tsv` (approved 2026-09-27 by Jens Nordmark (@nordmarj)), used only where no code join answers.
    A Wikipedia citation a reading shows to be another unit's page is refused for that pair only.
- <a id="map-credits"></a>**Every map credits its boundary data and that data's licence** (ruled 2026-11-15 by
  Jens Nordmark (@nordmarj)): geoBoundaries per country file, as its catalogue gives the file's source and
  licence (a file whose terms are unread is not used); the World Bank and OCHA COD-AB with theirs. A map drawn
  from OpenStreetMap-derived data shows "Contains data from OpenStreetMap (ODbL)" under the map, never behind a
  click. The share-alike maps (Austria's and Greenland's subdivisions) are kept and said to be CC BY-SA. A card that
  draws a line of a sea zone names the Flanders Marine Institute in its `source` (ruled 2026-12-30 by Jens Nordmark
  (@nordmarj)).
- <a id="gadm-credit"></a>**GADM is credited by a plain attribution, "GADM 4.1, https://gadm.org/"** (ruled
  2026-11-22 by Jens Nordmark (@nordmarj)); Austria's subdivisions credit the Government of Austria, CC BY-SA 2.0.
- **GeoNames is evidence and coordinates, never an authority** (2026-10-18). It is joined on its own Wikidata
  and Wikipedia link rows. A city's point comes only from a populated-place feature.
- <a id="quote-trim"></a>**A quote from a page that is not openly licensed, or from FOTW, is cut to its first 25
  words and "…"** (ruled 2026-11-15 by Jens Nordmark (@nordmarj)). The full text stays in the stored snapshot.
- <a id="geosiwk"></a>**geosiwk** is the Anki deck *Geography Stuff I Wanna Know*.
  - **It is credited where it is the original source** (2026-11-15, 2026-11-16): the note schema, the first
    import, and its own text.
  - **A geosiwk value that another source confirms cites that source.** A value resting on geosiwk alone keeps
    citing it.
  - **The geosiwk import never overwrote a cell, and never matched loosely.** It never imported a country card's
    `placeEng` and never dropped a type word from ours.

---

<a id="currency-notes"></a>
## 20. The Currency notes

Ruled 2026-12-22 by Jens Nordmark (@nordmarj), when he had the Currency note type built on the design he worked out
for it on 2026-12-21 and 22. The sections above are the Region note's rules. These are the Currency note's, for
`currencies.tsv`, one row per currency. Where a rule here says nothing, a value is written and cited as a Region
card's is.

<a id="currency-identity"></a>
### Which currencies, and their identity

- **One note per currency that a card's `currency` cell names** ([`currency`](#currency)): 157 on 2026-12-22, the
  two without an ISO code included. A currency is one note, however many places use it.
- **The places are generated**: every card whose `currency` cell names the currency, subdivisions included, in
  alphabetical order. They are never typed.
- **A currency is an entity of its own**, keyed `C000001`... in `entities.tsv`, its GUID frozen when the key was
  minted ([entity keys](#entity-keys)).
  - A table that holds cards and currencies side by side writes a currency as `ISO4217:<code>`, since five
    currency codes are also card codes: `MKD` is both the denar and North Macedonia.
  - A currency without an ISO code is written by its key.

<a id="currency-note-names"></a>
### The names

- **`currencyEng` is the currency's English Wikipedia article title**, as the `currency` cell writes it ([currency
  names](#currency-name)).
- **`currencyOri` is the full name, parallel to the English title** (`svensk krona`), in the languages of the
  issuing card's `language` ([`language`](#language-field)).
  - The bare unit word is written only where it is the one sourced form.
  - A currency whose issuing card's language is English repeats the English name.
- **A currency several countries share is written in the language of its issuing institution's seat or
  statute**: French for the CFA and CFP francs, English for the Eastern Caribbean dollar.
- **The euro's native name is `euro / ευρώ / евро`**, one form per alphabet, as Council Regulation (EC) No 974/98
  gives it in English, Greek and Bulgarian.
- **`currencyIPA` is the pronunciation of the unit word**, shown beside the full name, sourced as any IPA is
  ([IPA](#ipa)).

<a id="currency-note-values"></a>
### Code, sign, issuer and dates

- **`code` is ISO 4217 List One's code.** The numeric code and the minor units are generated from List One, never
  typed. The build checks every code against List One.
- <a id="unofficial-code"></a>**An established unofficial code counts where a source says it is used** (ruled
  2026-12-22 by Jens Nordmark (@nordmarj)).
  - `codeStatus` is then `unofficial`, and the card says so beside the code. The build checks that List One does
    not list it.
  - The Transnistrian ruble's `PRB` counts. The Somaliland shilling has no code (`-`): its article gives only
    abbreviations.
  - A local issue that the cards write under its parent currency takes no code of its own. Jersey's pound is
    written under Pound sterling; its unofficial code goes in the parent's note.
- **`symbol` is the first sign the currency's article lists**, the others in `#why`; the one the article names as the
  sign goes before an abbreviation listed ahead of it (`₺`, not `TL`). Where none is official, it is the first
  abbreviation, unless that is the code itself (the South Sudanese pound's `SSP`; ruled 2026-12-27 by Jens Nordmark
  (@nordmarj)). The back shows the sign with the code, `$ (USD)`.
  - Where the article gives the sign only as a picture, the first text form it gives is written (`руб` for the
    Belarusian ruble).
  - Where common fonts lack the character (the Saudi riyal's, the Omani rial's, the Maldivian rufiyaa's and the Kyrgyz
    som's), the card draws the sign.
- **`issuer` is the body the source names**; `-` only where a source says there is none. **`union` names the
  currency union**, where there is one. Both are shown on the back, with no card of their own.
- **`adopted` is the date the current code or denomination took effect**, not the name's first use.
  - The currency's article wins over ISO 4217 List Three, which is cited beside it.
  - Where the code changed but the money did not (the Albanian lek), the denomination's date stays, and the code
    change goes in `#why`. A new name at par is no new denomination either: the Omani rial dates from 1970, not 1973.
  - A date the source marks as approximate is written so, `c. 800` for the pound sterling. Where the article gives two
    dates, the year it calls the introduction stands; where no single date is certain, the cell is empty (ruled
    2026-12-25 by Jens Nordmark (@nordmarj)).
- **`ended` stays empty while List One lists the code.** An end in practice goes in the note (the Salvadoran
  colón).
- **`note` is as brief as a Region card's note** ([the note ruling](#note-field)): one or two sentences, about 100
  characters and never over 200, each fact cited in `#why`. It holds facts such as a withdrawn subunit, local issues
  at par, or an unofficial code.

<a id="currency-subunits"></a>
### Subunits

- **Three slots, `subunit1` to `subunit3`**, each with its fraction and sign.
  - They hold every subunit the source lists as current, informal and accounting units included (the mill). A
    withdrawn subunit is left out; it may go in the note (the Icelandic eyrir, since 2007). A subunit defined but never
    issued counts as nominal: the centime of Burundi and of Guinea (ruled 2026-12-25 by Jens Nordmark (@nordmarj)).
  - Slot 1 is the subunit at 1/100, or the official one; the others follow, largest first (dime before mill).
  - `-` where no subunit is in use.
  - A subunit's sign is the first the article lists, also where it stands in brackets after the name (`piastre (p)`).
- **The fraction is stored as its denominator** (`10`) and shown as `1/10`.
- **A subunit's name is written in lower case, as English writes `cent`**, German nouns excepted (`Rappen`); the
  source's form is kept in `#why`. Tunisia's 1/1000 is `millime`, the English article's main form.
- **Each slot's native form, IPA and recording follow the rules for the currency's own**:
  - A native form is written only in the languages of the currency's own native name, so a currency whose native name
    has no English half gets no English subunit there: the Kenyan shilling's `cent` stands as the English name alone
    (ruled 2026-12-25 by Jens Nordmark (@nordmarj)). A subunit that shows one form takes no IPA label.
  - A recording counts where it says the native form the card shows, in that language. An English `cent` plays
    for the United States dollar's cent and the euro's, not the Aruban florin's, whose `cent` is Dutch.
  - A recording in another accent of the same language counts, unless the IPA shown is another line's: Spain's
    `centésimo` is refused for Panama's and Uruguay's, whose IPA is Latin American.

<a id="currency-note-cards"></a>
### The cards

- **code -> currency and currency -> code**, where the currency has a code, an unofficial one included.
- **sign -> currency**, only where the sign is this currency's alone: `$` asks nothing. Case, dots and spaces do not
  tell two signs apart (`kr.` and `kr`), and a sign that another currency's article lists beside its own is shared too;
  `currency_sign_exclusions.tsv` lists those (ruled 2026-12-25 by Jens Nordmark (@nordmarj)).
- **currency and fraction -> the subunit's name**, one card per filled slot ("1/10 of the United States dollar":
  dime).
- **the subunit's name -> currency**, only where the name is this currency's alone and
  `currency_subunit_exclusions.tsv` does not list it. Its fraction card stays either way. The table lists two kinds
  of name, each ruled by hand:
  - a spelling of another currency's subunit (`jiao` and `chiao`, `öre` and `øre`);
  - a word that also names another currency (`rial`, the Moroccan dirham's subunit, is Iran's currency).
- **The back shows the places, the name origin and the recordings.** The name origin is the one the Region card
  shows ([a currency's name origin](#currency-origin)).

<a id="currency-deck"></a>
### The deck

- **In `World in Flashcards::Currencies`**, a subdeck of the world deck under its own pinned id. On AnkiWeb it is a
  part of its own, *World in Flashcards: Currencies*.
- **The currencies most places use come first** (the euro, the United States dollar), then the rest.
- **Tags**: each place's continent tag ([tags](#tags)), and the currency's kind:
  `WiF::currency-type::national`, `union`, `unofficial-code` or `no-code`.

---

<a id="feature-notes"></a>
## 21. The Physical Feature notes

Ruled 2026-12-25 to 2026-12-28 and 2027-01-01 by Jens Nordmark (@nordmarj). These are the rules for
`physical_features.tsv`, one row per feature; so far every one is a body of water. Where a rule here says nothing, a
value is written and cited as a Region card's is.

<a id="feature-identity"></a>
### Which features, and their identity

- **Seas**: the five oceans, the seas of IHO publication S-23, and the further ones Natural Earth labels first. A
  well-known strait comes in where an outline is at hand.
- **Lakes**: every one of at least 1,000 km², reservoirs, lagoons and salt lakes included. The cited area decides, not
  an outline's; where the source gives a range, its upper figure (2027-01-01).
  - Smaller lakes come in from a chosen list of widely known ones, such as Lake Geneva, the Dead Sea and Loch Ness
    (2027-01-01).
  - A dry or shrunken lake stays, with a note. A salt pan counts where its extent is steady.
- **A feature is an entity of its own**, keyed `P000001`... in `entities.tsv`, its GUID frozen when the key was minted
  ([entity keys](#entity-keys)). Its `code` is its Wikidata item, or its key where it has none.
- **Natural features and built ones have a note type each.**

<a id="feature-names"></a>
### The names

- **`placeEng` is the English Wikipedia article title.** A disputed name follows it too, with the other names in `note`.
  Two waters of one name show their country in brackets.
- **`placeOri` is given only for a water within one country**, in the language of the subdivision it lies in, where it
  lies in one. Where English is official there and only the English name has a source, that name is the native name too
  (2027-01-01).
- **`category` is the name's own word** (`gulf`, `strait`, `sound`), and plain `sea` for every sea. A lake keeps its
  specific kind: `reservoir`, `salt lake`, `lagoon`.

<a id="feature-values"></a>
### Where it is, and its facts

- **`countries` lists every card on the shore**, the largest share first, as codes.
- **`partOf` is the smallest feature that holds 90% of its area.** A gulf, bay or strait that its article puts in a sea
  is part of that sea, though less of it or none lies inside the sea's outline (2027-01-01). The ocean is the one the
  article names; where it names none, the measured share decides. The Mediterranean and the Baltic belong to the
  Atlantic, the South China Sea and the Indonesian seas to the Pacific; but the Strait of Malacca and the Savu Sea
  belong to the Indian Ocean, where their articles put them (2027-01-01).
- **A sea's `area` is measured on the outline drawn; every other fact is cited.** No area is given for a sea whose
  outline is only a label's shape. A lake whose size varies shows its article's area, with the range in `note`.
- `depth` is the greatest depth. `elevation` is for lakes, `length` for straits. `flowsInto` is the river, lake or sea a
  lake drains to.

<a id="feature-outlines"></a>
### Outlines and maps

- **The outline comes from the dataset nearest the water's cited limits**, named in `geomSource` and `geomId`. A lake is
  drawn from Natural Earth unless HydroLAKES and Overture agree with each other and not with it.
- **A water that no dataset outlines well is closed by hand**, the lines and their sources in `water_closings.tsv`.
- **The map gives context**: the water fills about half the longer side, and the map is at least 3,000 km wide.
- **Two cards, both of the map**: name the highlighted water, and tap the named one. A tap in a smaller sea inside the
  one asked is right; the reverse is wrong.

---

<a id="index-of-rule-names"></a>
## 22. Index of rule names

The names that cells use for a rule, and where the rule is.

| name in a cell | rule |
|---|---|
| the 2026-09-26 normalisation | [Captions](#captions) |
| the 2026-10-06 rule, the provisional-emblem rule | [Provisional](#provisional) |
| the 2026-10-18 convention, the English-IPA convention | [The IPA conventions of 2026-10-18](#ipa-8) |
| the (-ය) stand-alone convention | [Sri Lanka](#stand-alone-convention) |
| the Abkhazia ruling | [Qualifiers](#abkhazia-ruling) |
| the accent rule, the accent convention, the Commonwealth convention | [The IPA conventions of 2026-10-18](#ipa-9) |
| the additional-official-language ruling, the Mauritius ruling, the Sámi ruling | [Rulings on languages by country](#country-language-rulings) |
| the Addu ruling | [The Addu ruling](#addu-ruling) |
| the Albanian-first ruling | [The Albanian-first ruling](#albanian-first-ruling) |
| another-language rule, another-language-of-the-place convention | [Another language of the place](#another-language-rule) |
| the another-language ruling, the other-language rule | [Another language of the place](#another-language-rule) |
| the appointed-administration rule | [Appointed administration](#appointed-administration) |
| the appointed-administration ruling | [Appointed administration](#appointed-administration) |
| the at-most-two rule, the own-language-first rule, the region-language rule, the two-official-languages rule | [A region with a language of its own](#region-language-rule) |
| the Baikonur ruling | [The Baikonur ruling](#baikonur-ruling) |
| the bare-adjective convention, the adjective-only convention (overturned) | [Bare adjective](#bare-adjective) |
| the bilingual rule, the bilingual one-half rule | [The bilingual rule](#bilingual-rule) |
| the card-code rule | [Card codes](#codes) |
| the capital conventions, What a capital is | [What a capital is](#capital-conventions) |
| the capital rule (pictures) | [The capital rule](#capital-rule) |
| the capital's-insignia rule, the coextensive-capital ruling, the coextensive-capital rule | [The coextensive-capital ruling](#coextensive-capital-ruling) |
| the capital-qualifier rule | [The capital's names](#capital-qualifier-rule) |
| capitalisation ruling (2026-10-01) | [The title rule](#title-rule) |
| the capitalOri rule, the city-government-form rule, the official-name rule | [The capital's names](#city-government-form-rule) |
| the capitalOri ruling | [The capital's names](#city-government-form-rule) |
| the CERS rule | [What counts as the name](#gpaa-cers-rule) |
| the claimant-symbols ruling | [16. Disputed areas and claims](#disputed) |
| the closest-area rule | [Which dataset draws each card](#closest-area-rule) |
| the coextensive(-capital) rule, the department-uses-capital-arms ruling | [The coextensive-capital ruling](#coextensive-capital-ruling) |
| the Cook Islands ruling | [A governing body is not a unit type](#cook-islands-ruling) |
| the council's-flag ruling, the council rule | [A council's flag](#council-flag-ruling) |
| the council-flag ruling, the council's-page rule | [A council's flag](#council-flag-ruling) |
| the country-card rule | [A country card](#country-card-rule) |
| the country-card ruling, the country-card rule | [A country card](#country-card-rule) |
| the country-name rule, the country-card naming rule | [The country-name rule](#country-name-rule) |
| the crop rule | [The crop rule](#crop-rule) |
| the crosswalk key rule | [Card codes](#crosswalk-key) |
| the crop ruling | [The crop rule](#crop-rule) |
| the Crown Dependencies' English convention, the Guernsey pattern | [Rulings on languages by country](#country-language-rulings) |
| the currency ruling | [`currency`](#currency) |
| the Currency notes | [20. The Currency notes](#currency-notes) |
| the dialect rule, the sole-dialect-form convention | [Sole dialect form](#sole-dialect-form) |
| the dialect-line convention | [Sole dialect form](#sole-dialect-form) |
| the dropped-seed rule | [A seed ruling dropped on evidence](#dropped-seed-rule) |
| the dzongkhag-town ruling | [The dzongkhag-town ruling](#dzongkhag-town-ruling) |
| the emblem rule (2026-10-06) | [Provisional](#provisional) |
| the English recordings rule | [English recordings](#english-audio-rule) |
| the English rule | [English in `language`](#english-rule) |
| the English Wikipedia title rule, the title rule | [The title rule](#title-rule) |
| the everyday-language rule | [Everyday language](#everyday-language-rule) |
| the everyday-language ruling | [Everyday language](#everyday-language-rule) |
| the fair-use ruling | [The licence ruling](#fair-use-ruling) |
| the flag ruling (of 2026-09-27) | [No government, no flag](#no-government-no-flag) |
| the FOTW joins | [A FOTW page joins a region](#fotw-joins) |
| the French-administration convention, the local-form ruling | [The local-form preference](#local-form-ruling) |
| the generic-logo ruling | [The generic-logo ruling](#generic-logo-ruling) |
| the geographic-outline ruling | [Geographic outline](#geographic-outline-ruling) |
| the geometry rule | [The geometry rule](#geometry-rule) |
| the Ghana convention, the Ghana ruling | [The Ghana convention](#ghana-convention) |
| the GPAA/CERS rule | [What counts as the name](#gpaa-cers-rule) |
| the groups-of-two-or-three rule (overturned) | [Near-duplicates](#near-duplicates) |
| the Haiti ruling | [The Haiti ruling](#haiti-ruling) |
| the hand-box rule | [Lettering the detector missed or misread is boxed by hand](#hand-boxes) |
| the historical-range rule, the historical-picture ruling | [Historical range](#historical-range) |
| the Iceland ruling, the 'no seat in law' rule | [No seat in law](#no-seat-in-law) |
| the Indian English ruling | [Rulings on languages by country](#indian-english-ruling) |
| the internal-waters rule | [Internal waters](#internal-waters-rule) |
| the IPA convention | [The IPA convention](#ipa-convention) |
| the IPA ruling (2026-09-30) | [The bilingual rule](#bilingual-rule) |
| the island rule | [Which dataset draws each card](#island-rule) |
| the Japanese-emblem ruling | [Stylised characters](#japanese-emblem-ruling) |
| the joined-IPA rule, the joined-word-by-word rule | [Joined and derived IPA](#joined-ipa) |
| the Keelung ruling | [The Keelung ruling](#keelung-ruling) |
| the lake rule, the world lake rule, the ordinary lake rule | [The lake rule](#lake-rule) |
| the language rule (2026-10-01) | [`language`: the language of the native names](#language-field) |
| the language-name rule | [Language names](#language-name-rule) |
| the Latin ruling, the Latin-legibility rule, the other-script rule | [The Latin-legibility ruling](#latin-legibility-ruling) |
| the Latin-legibility ruling, the legibility ruling, the Latin-lettering rule, the script ruling, the masking rule of 2026-09-17/26 | [The Latin-legibility ruling](#latin-legibility-ruling) |
| the level-0 rule, the level-0 polity-type rule, the polity-type ruling | [A country card's category](#polity-type-rule) |
| the licence ruling | [The licence ruling](#licence-ruling) |
| the longer-form rule | [The longer-form rule](#longer-form-rule) |
| the low-resolution (scroll) ruling | [Low-resolution scroll](#low-resolution-scroll) |
| the low-resolution ruling, the low-resolution scroll ruling, the low-resolution-scroll ruling | [Low-resolution scroll](#low-resolution-scroll) |
| the Macedonian rule | [IPA derived by rule](#ipa-by-rule) |
| the masking-script rule | [Which scripts are read](#masking-scripts) |
| the Montenegro ruling | [The Montenegro ruling](#montenegro-ruling) |
| the N'Djamena convention | [The N'Djamena convention](#nDjamena-convention) |
| the name drawn as the design is kept ruling | [A name drawn as the design](#name-drawn-as-design) |
| the name-covering rule | [The name-only rule](#name-only-rule) |
| the name-only rule, masks cover the name | [The name-only rule](#name-only-rule) |
| the naming policy | [The naming policy](#naming-policy) |
| the national rule, the nationwide rule | [The nationwide rule](#nationwide-rule) |
| the national-flag refusal | [The national-flag refusal](#national-flag-refusal) |
| the national-flag refusal ruling | [The national-flag refusal](#national-flag-refusal) |
| the national-recognition rule | [National recognition](#national-recognition-rule) |
| the native-name ruling, the native-type-word rule, the type-word ruling | [The type-word rule](#type-word-rule) |
| the native-recordings rule | [Native recordings](#audio-rule) |
| the near-duplicate ruling, the near-duplicate caption rule | [Near-duplicates](#near-duplicates) |
| the no-fair-use rule | [The licence ruling](#fair-use-ruling) |
| the no-flag ruling, the no-body ruling, the tier-B ruling, the country-wide China ruling | [No government, no flag](#no-government-no-flag) |
| the no-image ruling | [A region with no flag or emblem of its own](#no-image) |
| the no-named-seat ruling, the no-seat ruling | [No named seat](#no-named-seat) |
| the no-value-of-its-own rule | [No value of its own](#registry-none) |
| the none-found convention | [The none-found convention](#none-found-convention) |
| the none-found ruling | [The none-found convention](#none-found-convention) |
| the Northern Cyprus rule | [The Northern Cyprus rule](#northern-cyprus-rule) |
| the not-every-banner(-is-a-government's) rule | [Not every banner](#not-every-banner) |
| the not-every-banner-is-a-government's rule | [Not every banner](#not-every-banner) |
| the note ruling | [The note field](#note-field) |
| the otherLanguages rule | [`otherLanguages`](#other-languages) |
| the outline holds | [Which dataset draws each card](#outline-holds) |
| the placeOri conventions, the short-form (placeOri) convention | [The placeOri conventions](#placeori-conventions) |
| the polity-type rule, the level-0 category rule | [A country card's category](#polity-type-rule) |
| the Portugal ruling, the official-flags rule, if official we keep them | [If official, it is kept](#portugal-ruling) |
| the pre-masked copies rule, the pre-masked-copies rule, the pre-masked-copy ruling, the unredacted-original rule | [Pre-masked copies](#premasked) |
| the provisional-code rule | [Card codes](#provisional-codes) |
| R1, the decided capital point | [Rule R1](#r1) |
| the rayon ruling | [The rayon ruling](#rayon-ruling) |
| the registry-fields ruling | [11. Registry fields: ISO codes, currency, calling code, ccTLD](#registry-fields) |
| the ring ruling | [Ring band](#ring-band-ruling) |
| the ring-band ruling | [Ring band](#ring-band-ruling) |
| the rule for a city that is its own first-level unit | [A city that is its own first-level unit](#rule-7) |
| the rule of 2026-11-01 (audio) | [Native recordings](#audio-rule) |
| the rule of 2026-11-07 (audio) | [English recordings](#english-audio-rule) |
| the Saba ruling | [The Saba ruling](#saba-ruling) |
| the same-name rule | [The same-name rule](#same-name-rule) |
| the same-spelling rule, the same-spelling IPA rule | [The same-spelling ruling](#same-spelling-ruling) |
| the same-spelling ruling | [The same-spelling ruling](#same-spelling-ruling) |
| the seat rule, the working-seat rule | [The seat rule](#seat-rule) |
| the Sevastopol rule | [Status](#sevastopol-ruling) |
| the Sevastopol ruling | [Status](#sevastopol-ruling) |
| the several-currencies ruling | [Several currencies](#several-currencies) |
| the several-languages rule | [Several languages of its own](#several-languages-rule) |
| the shared-flag ruling, the shared-flag rule | [The shared-flag ruling](#shared-flag-ruling) |
| the shared-name convention, the shared-name ruling | [The same-name rule](#same-name-rule) |
| the short-form convention | [The short-form convention](#short-form) |
| the Siachen ruling | [Status](#siachen-ruling) |
| the skip-when-unsure ruling | [Skip when unsure](#skip-when-unsure) |
| sources that lag together | [Choosing a capital from the sources](#lagging-sources) |
| the specific-term rule, the 2026-09-18 ruling, the category rule | [The specific-term rule](#specific-term-rule) |
| the station rule | [The station rule](#station-rule) |
| the Tabuk ruling | [The Tabuk ruling](#tabuk-ruling) |
| the Tamazight ruling | [The Tamazight ruling](#tamazight-ruling) |
| the twin-town exception | [Choosing a capital from the sources](#twin-town-exception) |
| the type-word rule | [The type-word rule](#type-word-rule) |
| the typo rule, the obvious-typo convention | [The typo rule](#typo-rule) |
| the UK-line ruling | [English names: the UK line](#english-uk-line) |
| the village-name rule | [The village-name rule](#village-name-rule) |
| the Western Sahara ruling | [The Western Sahara ruling](#western-sahara-ruling) |
| the whole-name rule | [The whole-name rule](#whole-name-rule) |
| the working-language rule | [Working languages](#working-language-ruling) |
| the working-language ruling | [Working languages](#working-language-ruling) |

<a id="index-by-date"></a>
## 23. Index by date

A cell may name a rule by its date alone ("the ruling of 2026-10-13"). Where one day holds several rulings, the
field the cell is about tells you which one applies.

| date | rulings |
|---|---|
| 2026-09-07 | [naming policy](#naming-policy), [qualifiers](#qualifiers); [a repair undoes only its defect](#repair-undoes-defect); [a physical feature is not a unit](#physical-feature) |
| 2026-09-11 | [several native names in one cell](#several-native-names); [renamed codes](#renamed-codes) |
| 2026-09-14 | [country-name rule](#country-name-rule); [Montenegro ruling](#montenegro-ruling); [provisional codes](#provisional-codes); [crosswalk key](#crosswalk-key); seal and arms both; remote islands; `XAD`; [twin-town exception](#twin-town-exception); [sources that lag together](#lagging-sources) |
| 2026-09-15 | [IPA convention](#ipa-convention) and its parts; [what a capital is](#capital-conventions); [placeOri conventions](#placeori-conventions); [local-language names](#local-language-name); geosiwk as a source; [adjudicated values](#adjudicated) |
| 2026-09-16 | [masking rules](#masking-rules-2026-09-16): geographic outline, unmaskable pictures kept, hand boxes; Madagascar's regions and their codes |
| 2026-09-17 | [Latin legibility](#latin-legibility-ruling); [council's flag](#council-flag-ruling); [coextensive capital](#coextensive-capital-ruling); [shared flag](#shared-flag-ruling); [fair use](#fair-use-ruling) (superseded); [historical range](#historical-range); a picture in the wrong role is moved |
| 2026-09-18 | [specific term](#specific-term-rule), [local form](#local-form-ruling), [rayon](#rayon-ruling); [Cook Islands](#cook-islands-ruling); [status](#status), [Sevastopol](#sevastopol-ruling); `category` editable |
| 2026-09-20 | [Western Sahara](#western-sahara-ruling); [country card's category and status](#status); Mexico City's qualifier; [seeds](#seed) |
| 2026-09-21 | [Baikonur](#baikonur-ruling); Baikonur and Guantánamo drawn |
| 2026-09-25 | [internal waters](#internal-waters-rule) |
| 2026-09-26 | [region's own language](#region-language-rule); [`otherLanguages`](#other-languages); [whole name](#whole-name-rule); [N'Djamena](#nDjamena-convention); [captions and near-duplicates](#captions); [note](#note-field); [`mem`](#mem); [name-only](#name-only-rule); [what counts as the name](#what-counts-as-the-name); [script refinement](#latin-legibility-ruling); [Japanese emblems](#japanese-emblem-ruling); [Sri Lanka, New Zealand, Marshall Islands](#single-name-rulings); localised qualifiers; [panel water](#water); [level-0 outlines](#closest-area-rule); [the outline holds](#outline-holds); [FOTW joins](#fotw-joins) |
| 2026-09-27 | [no government, no flag](#no-government-no-flag); [layer order](#layers); [lake rule](#lake-rule); [subdivision water](#subdivision-water); FOTW page over seed; Turkish governorship logos; level-0 replacement criteria; [dropped-seed rule](#dropped-seed-rule); [island rule](#island-rule) |
| 2026-09-28 | [low-resolution scroll](#low-resolution-scroll); [masking-script rule](#masking-scripts) |
| 2026-09-29 | [ring band](#ring-band-ruling); [name drawn as design](#name-drawn-as-design); [Keelung](#keelung-ruling); [registry fields](#registry-fields) |
| 2026-09-30 | [title rule](#title-rule); [none-found (registry fields)](#none-found-convention); [several currencies](#several-currencies); NANP; [several languages](#several-languages-rule); [bilingual](#bilingual-rule); [Haiti](#haiti-ruling); [capitalOri](#city-government-form-rule); [a city as its own unit](#rule-7); notes on sovereignty; Gibraltar; ruled codes; closing a question |
| 2026-10-01 | [type word](#type-word-rule); [English rule](#english-rule); [country card](#country-card-rule); [nationwide](#nationwide-rule); [skip when unsure](#skip-when-unsure); [otherLanguages narrowed](#what-counts), [everyday language](#everyday-language-rule), [national recognition](#national-recognition-rule); [none-found (otherLanguages)](#none-found-convention); [no seat in law (Iceland)](#no-seat-in-law); capitalOri narrowed; title capitalisation; Omani logos |
| 2026-10-02 | [Saba](#saba-ruling); [Sámi](#nationwide-rule); pre-2000 census; [Tabuk](#tabuk-ruling) |
| 2026-10-03 | [working language](#working-language-ruling); [Tamazight](#tamazight-ruling); [Gambia](#title-rule); [Portugal](#portugal-ruling); Bolivia's order; [defunct units, Northern Cyprus](#defunct); China's ban; Antarctic claims; South Sudan, Atauro and French Guiana from Overture; Halabja |
| 2026-10-04 | [seat rule](#seat-rule); Mauritius; India; `XQN`, Rockall; [minted codes](#non-iso-codes) `XQN`, `XRK` |
| 2026-10-05 | fund codes and no own value ([registry](#registry-none)) |
| 2026-10-06 | [provisional emblems](#provisional); [pre-masked copies](#premasked); [GPAA/CERS](#gpaa-cers-rule); scars accepted; [2,000 km framing](#framing) |
| 2026-10-07 | de facto states; seal and arms restated; Tibet |
| 2026-10-08 | [disputed areas](#disputed); [the claimant cards' codes](#claimant-codes) |
| 2026-10-11 | [overseas at 400 km](#overseas) |
| 2026-10-13 | [ice shelves](#ice-shelves); [no seat in law](#no-seat-in-law); [capitalEng](#capital-names); [city-government form](#city-government-form-rule); [council logo](#council-flag-ruling), [appointed administration](#appointed-administration), [generic logo](#generic-logo-ruling); [compose and crop](#compose); [IPA by cutting](#whole-name-rule); [Albanian first](#albanian-first-ruling); Mali `-`; framing of cut parts, locator dots |
| 2026-10-16 | [both panels](#panels); [panel floors](#panel-zoom); [a subdivision's sea zones, Oecusse](#subdivision-zones) |
| 2026-10-17 | [panel rings](#panel-rings); Overture panels; rivers; Serranilla |
| 2026-10-18 | [joined IPA, same spelling](#joined-ipa); [IPA conventions](#ipa-2026-10-18); [provisional flags](#provisional); [emblem as flag's charge](#emblem-is-flags-charge); non-English infobox files; Guernsey parishes; amanah logos; GeoNames |
| 2026-10-19 | [R1](#r1); [IPA by rule](#ipa-by-rule); [dzongkhag town](#dzongkhag-town-ruling); [Addu](#addu-ruling); [FOTW images](#fotw-images); León and Rivas; homograph exonyms; open year ranges; atoll countries; English always shown |
| 2026-10-20 | [entity keys and GUIDs](#entity-keys); [licence](#licence-ruling); [English UK line](#english-uk-line); [vocalised IPA](#vocalised-ipa); [WikiPron join](#wikipron-join); reorganised units; Burkina Faso `-` |
| 2026-10-21 | [ISO codes for cards](#codes), [Svalbard's code](#svalbard-code); licence details; FOTW terms; PCGN; Beyla; new units' no-image |
| 2026-10-22 | [geometry rule](#geometry-rule); [held ground](#held-ground); the 2022 oblasts; Algeria, Tok Pisin, Somali; [disputed areas from Overture's parts](#overture-parts) |
| 2026-10-23 | [our own redraws](#redraws) |
| 2026-10-27 | the Republic of the Congo's outline; ground a new release of Overture leaves in no region given back |
| 2026-10-28 | North Macedonia; Kazakhstan's capitals; Botswana; Saint-Barthélemy; Haa Dhaalu |
| 2026-10-29 | [M49 and tags](#tags); capital dot colour |
| 2026-11-01 | [native audio](#audio-rule); [panel frames](#panel-frames); APIs and robots.txt |
| 2026-11-07 | [English audio](#english-audio-rule); island panels take Overture's coast |
| 2026-11-08 | [added lake replaces NE's copy](#water); more audio sources; country tag; Palestine's sovereignty |
| 2026-11-09 | [tags](#tag-rules) |
| 2026-11-11 | Kiribati; Perim; Greenland's islands |
| 2026-11-12 | contested seas; zone holes; Halaib; Perejil |
| 2026-11-15 | [type phrase never masked](#type-phrase-never-masked); [quote trimming](#quote-trim); licence credits; [map credits](#map-credits) |
| 2026-11-16 | [third level](#other-area); Malta; Palestine's governorates; Uganda; [line weight](#line-weight); Jerusalem capital; no local-tier tag |
| 2026-11-17 | [`#why` content-only](#dash-sentinel); [if official, it is kept](#portugal-ruling); [Ghana convention confirmed](#ghana-convention); [IPA rulings](#ipa-2026-11-17); Palestine's governorates' flags and emblems; edges between datasets accepted |
| 2026-11-19 | [Null Island](#null-island); [the only type phrase of its kind masked](#type-phrase-never-masked) |
| 2026-11-22 | [capital qualifier](#capital-qualifier-rule); [Indian English](#indian-english-ruling); [language names](#language-name-rule); [Siachen](#siachen-ruling); [Abkhazia](#abkhazia-ruling); [GADM's attribution](#gadm-credit) |
| 2026-11-29 | [currency names](#currency-name); [composed captions](#composed-captions); [its capital city](#capital-city-caption); [namesake capitals](#namesake-capitals); notes end with a full stop; long names, mottos and initials masked; framed flag as emblem; typed native qualifiers stripped; [part rings](#part-rings); [frame growth](#frame-growth); panel zoom on the largest part; Jan Mayen shows NO-22 |
| 2026-12-01 | [picture meanings](#picture-meanings): where they show, one field per slot, official first, countries first |
| 2026-12-02 | [picture meanings](#picture-meanings): no name opener, 20-35 words; the `history` basis; a quoted official text counts |
| 2026-12-02 | [picture meanings](#picture-meanings): a cited official text counts; robots read for Claude-User; subdivisions from SE, NO, FI, DE on; the import steps for the release |
| 2026-12-04 | [picture meanings](#picture-meanings): a saved PDF is a download; a library's or museum's text is not the unit's own; the coextensive-capital ruling extended; the robots check read longest-rule-first, the agents' reading standing; only robots.txt binds |
| 2026-12-05 | [Internet domain cards](#cctld): two card types appended to the Region note type, both ways, the usual place answer, in ::Regions, with the next release and its import steps |
| 2026-12-06 | [Internet domain cards](#cctld): no note on the `place -> domain` back; [currency](#currency-name): two codes of one cell never share a name (Venezuela); [the currency card](#currency), `place -> currency`, one way; [currency recordings](#currency-audio), each button beside its own currency; [calling codes](#calling-code): a reservation by name counts (+970), bare codes outside the NANP, an ITU note naming the unit counts; [the calling code cards](#calling-code-cards), both ways, a shared code naming the other places |
| 2026-12-08 | [second level](#second-level): cards for a region-like second tier, Belgium's provinces first; the fourth level's tag and captions; the region tag; the grey gap; first-level borders drawn like the tier's own; the qualifiers kept |
| 2026-12-09 | [second level](#second-level): first-level borders drawn heavier on the tier's maps where the tier nests, replacing the rule of 2026-12-08; France's departments and Spain's provinces; a unit that is a first-level card gets no second |
| 2026-12-10 | [a Latin form that is not almost the modern name](#what-counts-as-the-name) kept |
| 2026-12-11 | [a unit's official number](#what-counts-as-the-name) masked |
| 2026-12-14 | [second level](#second-level): Bosnia and Herzegovina's ten cantons; the two-form native names; the symbols in use |
| 2026-12-15 | [second level](#second-level): Italy's provinces, the Philippines' provinces, Bangladesh's districts, Morocco's provinces and prefectures; several capitals named; independent cities as grey gaps; the gonfalone as a second flag; Wikipedia's list of current flags as a compiler's listing; Fiji's provinces; [a seat that is a town in another municipality](#capital-conventions) |
| 2026-12-15 | [second level](#second-level): Côte d'Ivoire's regions |
| 2026-12-16 | [second level](#second-level): the notes of Western Sahara provinces split by the wall; Laayoune spelt as its articles now are |
| 2026-12-17 | [second level](#second-level): a Moroccan card's language where only its capital has a Tifinagh half; the Philippine provinces' native names from their Tagalog articles; [part rings](#part-rings) cut by the map's edge (replaced 2026-12-28); [a currency's name origin](#currency-origin); [a country-level card's currency from its own article](#currency-own-article), currencies without a code, Tristan da Cunha's sterling |
| 2026-12-18 | [second level](#second-level): a Fijian province's capital, named where two sources agree |
| 2026-12-19 | [licences](#licence-ruling): the provincial seals Cambodia sets by official order read as free; the Turkish governorships' logos redrawn where FOTW has no drawing of the logo in use; [our own redraws](#redraws) simple enough not to look like a copy; the 140 px floor on the longer side; `En-us-Man` refused |
| 2026-12-19 | [the sea tint left off](#tint-background) where it would be a background colour |
| 2026-12-19 | [recordings](#audio-rule): French titles joined whatever their case, one recording for a shared capital; [one IPA for a shared capital](#same-capital-ipa); [second level](#second-level): the type word in an Ivorian region's native name |
| 2026-12-21 | [second level](#second-level): South Africa's district and metropolitan municipalities; Hong Kong's districts and Niue's villages; a Fijian council office named by its town; a capital's Hindi half from its own Hindi page; [recordings](#audio-rule): the `Zgh` series; [capital points](#r1): one point for a shared capital |
| 2026-12-22 | [the Currency notes](#currency-notes): one note per currency, its names, code, sign, issuer and dates, three subunit slots, its cards and its deck; [an established unofficial code](#unofficial-code) counts (the Transnistrian ruble's PRB); [recordings](#audio-rule): `Yue-` titles are Cantonese; [second level](#second-level): South Africa's names and capitals, Alofi's two villages, Islands District's capital; files free only in the United States not used; arms on white as a flag; two English recordings refused |
| 2026-12-23 | [second level](#second-level): China's prefecture-level units, their codes, outlines, languages, capitals and pictures; China's provinces drawn from Overture |
| 2026-12-24 | [second level](#second-level): two second-level units of one name and type; the Chinese cities' capital points and recordings; the claims drawn on Tibet's prefecture-level cards; [a replaced lake in two countries](#lake-rule) |
| 2026-12-25 | [the Currency notes](#currency-notes): signs compared with case and dots aside, no English half in a subunit's native form, never-issued subunits, dates the sources leave open; [IPA](#whole-name-rule): one IPA of a bilingual name labelled, two variants kept, a card's own language first; [recordings](#audio-rule): the Jyutping join; [capital points](#r1) by hand from GeoNames; ["the" before a District Municipality](#namesake-capitals); the Marshall Islands' [short names](#title-rule); Manx and Canadian French [IPA](#ipa-2026-11-17); [numbers, initials and near-Latin names masked](#what-counts-as-the-name); translated [quotes](#sources); [the Physical Feature notes](#feature-notes): which waters, their names and their facts |
| 2026-12-26 | [the Physical Feature notes](#feature-outlines): the map's context, waters closed by hand; [second level](#second-level): China's maps in parts |
| 2026-12-27 | [second level](#second-level): the maps of Italy, the Philippines and Morocco in parts, South African native names, minority languages made official by a regulation; [every sea zone's border](#zone-borders) |
| 2026-12-28 | [the Physical Feature notes](#feature-notes): a note type each for natural and built features, better lake outlines, a tap in a smaller sea; [split capitals](#seat-rule) list every city, [Japanese and South Korean capitals](#montenegro-ruling), Saipan, [Algeria's Tamazight halves](#capital-names); [laws that protect a language](#recognition-rulings), [North Macedonia](#country-language-rulings); sub-provincial cities, [Trinidad and Tobago](#cook-islands-ruling); [`+379`](#calling-code); authors not stated; maps: Fiji's and Spain's [outlines](#closest-area-rule), islands added, [part rings](#part-rings) whole, strips between datasets, the zones' own coast, [lagoons](#subdivision-water) |
| 2026-12-29 | [third level](#other-area): Abyei and Nevis; [second level](#second-level): Sri Lanka's provinces above its districts; [units no dataset draws](#unit-no-dataset): Lefke District, Greater Lomé, Rose Atoll; Nepal's, Rwanda's and Peru's tiers and the United Kingdom's councils; England's ceremonial counties as area cards; [their pictures](#england-pictures), [Peru's](#peru-pictures); slips in titles, names in Peru, Nepal, Scotland and Northern Ireland; [governments in two places](#seat-rule); [satellite pictures](#satellite-points); sea lochs; the type phrase on [area cards](#type-phrase-never-masked) |
| 2026-12-30 | England's provisional [codes](#provisional-codes); [captions](#capital-city-caption) between a department and its province; [one lake drawn twice](#lake-rule); [the sea lines' credit](#map-credits); Swains Island's name; [IPA](#ipa-2026-11-17) on Peru's cards |
| 2026-12-31 | [third level](#other-area): Germany's ten regional bodies, Spain's eleven islands, Easter Island, the Val d'Aran and Alsace, their categories and their tap cards; [the rest of the country in grey](#area-card-grey); [the pale rim](#pale-rim); [flags in use without an act](#portugal-ruling); [recordings](#english-audio-rule): `Munster` refused for Münster |
