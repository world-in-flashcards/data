# World in Flashcards: data

The master tables behind the [World in Flashcards](https://github.com/world-in-flashcards/decks) decks: every
value a card shows that a person or a reading decided, and why. One row per region, keyed on its ISO 3166 code (or
a GADM code where ISO has none).

These are **the master tables**: the deck generator reads them from here, and every deck version is built from a
commit of this repository. Corrections are welcome as issues or pull requests (see [Reporting an
error](#reporting-an-error)).

## The tables

Each file is one of five kinds: **decided** (a value or ruling a person or a reading made, with its reason; edit it
to change the deck), **measured** (written by a generator tool from every card's rendered map; regenerated, never
edited by hand), **generated** (written by a generator tool from the project's own records; never edited by hand),
**reference** (a published list kept as given) or **bookkeeping** (the state of the work, which no card shows).

**What a card says**

| file | kind | holds |
|---|---|---|
| `regions.tsv` (named `notes.tsv` until 2026-12-21) | decided | each card's hand-entered fields (English and native names, capital, IPA, captions, languages, status, category, codes, currency, calling code, domain, capital coordinates) and `#why`, the reason for each value |
| `entities.tsv` | decided | the stable identity of every card and every currency: project key, code, the note GUID Anki uses, live or defunct |
| `code_history.tsv` | decided | every card code ever changed: old and new code, date, reason, ruling, evidence |
| `gadm_iso.tsv` | decided | which GADM unit each ISO-keyed card is drawn from, and the basis for the key (identifiers only) |
| `defunct.tsv` | decided | units a boundary dataset still draws that no longer exist as drawn: their last values, successors and source; kept out of the deck |
| `capital_points.tsv` | decided | each capital city's point, the source it was chosen from by rule R1, or the open question about it |
| `audio.tsv`, `audio_eng.tsv` | decided | the one recording chosen for each half of a native or English place or capital name: the Commons file, its source, licence and author |
| `currency_origin.tsv` | decided | what each currency is named after, one sentence per ISO 4217 code, from the currency's own English Wikipedia article |
| `audio_currency.tsv` | decided | the one English recording chosen for each currency, played on the `place -> currency` card: the Commons file, its source, licence and author |
| `currencies.tsv` | decided | the Currency notes, one row per currency a card's `currency` cell names, keyed on its project key: English and native names, IPA, sign, code, up to three subunits with their fractions, native forms and IPA, issuer, union, dates, a note, and `#why` (see RULES.md, [The Currency notes](RULES.md#currency-notes)) |
| `currency_subunit_exclusions.tsv` | decided | the subunit names that ask for no currency: a spelling of another currency's subunit (`öre`, `øre`), or a word that also names another currency (`rial`) |
| `currency_sign_exclusions.tsv` | decided | the signs that ask for no currency because another currency's article lists the same sign beside its own (the Thai baht's `฿`, also the Panamanian balboa's) |
| `audio_currency_subunit.tsv` | decided | the one recording chosen for each subunit's native name, `-` where none is usable: the Commons file and why it counts |
| `types.tsv` | decided | what each unit type is called in English, and the qualifier a card adds when two answers collide |
| `type_words.tsv` | decided | the same type words in the country's own language, in their inflected forms |
| `m49.tsv` | reference | UN M49 as the UN Statistics Division publishes it: each country's region, for the continent tags |
| `m49_placements.tsv`, `m49_subdivisions.tsv` | decided | cards M49 does not list, placed by an M49 country or region; subdivisions on another continent than their country |
| `landlocked.tsv`, `un_nsgt.tsv` | reference | the landlocked and doubly landlocked countries, and the UN's non-self-governing territories, from the Wikipedia lists cited, joined on card codes: two feature tags |

**Which flags and emblems a card gets**

| file | kind | holds |
|---|---|---|
| `choices.tsv` | decided | the file chosen for a card's flag or emblem slot, and who chose it |
| `rejected.tsv` | decided | files refused for a slot, so no later search brings them back |
| `no_image.tsv` | decided | rulings that a unit has no flag or emblem of its own, with the evidence and its tier |
| `no_image_overturned.tsv` | decided | rulings of the first no-image seed that were dropped on evidence about the unit, so re-seeding never writes them back: the evidence and the date |
| `masks.tsv` | decided | the boxes of lettering painted out of a picture so its question does not name the answer, keyed on the file's SHA-256 |
| `mask_review.tsv` | decided | a person's or reader's verdict on each masked picture as drawn: `clean`, `name-legible`, `damaged` or `kept-unmasked` |
| `fotw_links.tsv` | decided | a reader's link from a card to its page on FOTW Flags Of The World, where no code joins them |
| `hotw_links.tsv` | decided | the same for Heraldry of the World; empty, as the site could not be read |
| `geosiwk_hand.tsv` | decided | the ruling on each note of the model deck (Geography Stuff I Wanna Know) that no name could match to a card |
| `card_rulings.tsv` | decided | rulings on single cards and the country lists they apply to: a unit with no capital, a capital withheld, twin towns, a capital's affixes and script, refused recordings, regions coextensive with their capital, the feature tags held by code, the cards with no click card, the countries an IPA rule or a masking script applies to, PCGN's romanisation notes, the register's glosses, FOTW cites refused |

**What the boundary datasets are taken to say**

| file | kind | holds |
|---|---|---|
| `dataset_codes.tsv` | decided | which card code a dataset's unit takes where the dataset carries none, or carries a defective one: Overture's divisions, COD-AB's P-codes, the World Bank's codes, geoBoundaries' damaged codes, Natural Earth's units refiled or merged; and the codes a source uses for a country card that has no ISO code (Kosovo) |
| `unit_items.tsv` | decided | the Wikidata item a unit is, where no dataset or ISO code joins it; and the items refused as some other place |
| `code_keys.tsv` | decided | the ISO 3166-2 key of a subdivision card where one dataset alone gives it and a reading confirmed it; a dataset's codes for a country refused as sitting on the wrong ground; the code a card shows where the register holds two; the codes used before ISO assigns one; and a card kept on its GADM code |
| `code_repairs.tsv` | decided | codes a source gets wrong and what they should be: Natural Earth's valid codes on the wrong polygon, codes the register has since replaced, a factfile's misprint |
| `level0_units.tsv` | decided | the country-level cards with no ISO code or no plain dataset row: the Antarctic claims, the de facto states, Rockall, Null Island and the rest, each with the dataset unit it is drawn from and a point it must cover |
| `second_level_units.tsv` | decided | the second-level subdivisions that get cards of their own (the provinces, cantons, districts and departments of the countries RULES.md names under the second level): each card's code, the dataset and level that draw it, the dataset's unit, the first-level card it lies in, its category and a point it must cover |
| `second_level_gaps.tsv` | decided | the gaps on a second level's maps: first-level units of their own (the Brussels-Capital Region) and ground no unit of the tier holds (the Philippines' independent cities), each with the country, the first-level card or `-`, the dataset, level and unit or units, and a point inside it |
| `second_level_parts.tsv` | decided | the parts a big country's second-level maps are drawn in (China's Northeast, Italy's islands): each first-level card, its country, its part, and whether the part's map is framed on its main landmass or on all of it |
| `claimant_units.tsv` | decided | the subdivision cards a claimant state draws over ground another state's card holds, each with how its ground is drawn |
| `reorganised_units.tsv` | decided | units a reorganisation created that no dataset draws yet, carved or cut from the units that do |
| `held_ground.tsv` | decided | ground drawn as one card's though its dataset files it elsewhere or nowhere: disputed areas that are whole cards, exclaves, land a release dropped |
| `geometry_repairs.tsv` | decided | defects in GADM, geoBoundaries, Overture and Natural Earth geometry and how each is mended - ground filed under the wrong unit, swapped rows, missing islands - each guarded by points from another source |
| `text_repairs.tsv` | decided | defects in GADM's text - names cut at 32 characters, misspelt type words, native names joined without a separator - and which half of a two-script native name is kept |
| `dataset_types.tsv` | decided | the category a dataset's type word, or a country's whole dataset, gives its units |
| `source_terms.tsv` | reference | the source and licence each geoBoundaries country file states, and GADM's exception for Austria |
| `level0_rulings.tsv` | decided | which dataset draws a country card's own outline where a person ruled it, the cards whose sources split along a sovereignty line, and why no source passes the outline tests for some cards |

**How the maps are drawn**

| file | kind | holds |
|---|---|---|
| `disputed_areas.tsv` | decided | each disputed area: who holds it, who claims it, and how the cards draw it |
| `disputed_units.tsv` | decided | the subdivision cards that are their country's claiming unit for a disputed area; `acts_for` names the claimant a unit acts for where that is not its own country (Western Sahara's provinces, for Morocco, east of the Berm) |
| `disputed_seas.tsv` | decided | which card draws each overlapping or jointly administered sea zone (Marine Regions ids) |
| `subdivision_land.tsv`, `subdivision_trim.tsv` | decided | countries whose subdivisions are cut to Natural Earth's land, or to the country card's own outline |
| `subdivision_water.tsv` | decided | subdivision cards drawn less a lagoon or bay their dataset draws as land |
| `subdivision_overture_land.tsv` | decided | atoll countries whose units are their region's whole area cut to Overture's land |
| `added_lakes.tsv` | decided | lakes Natural Earth omits, added from Overture, and the cards that draw them; `CHN-l2`, `ITA-l2`, `MAR-l2` and `PHL-l2`, here and in `disputed_cards.tsv`, are the whole-country maps the second-level tap cards use |
| `question_map_lists.tsv` | decided | the maps and cards each rule of the tap-the-region card's question maps applies to, as a measurement found them: maps whose slivers are dropped, rings left off or kept, dashed outlines, specks and their marks, cards drawn as their own region, a host's ground under a card |
| `excluded_lakes.tsv` | decided | water the lake rule would add that is not a lake - sea bays, river channels, marshes - each by its Overture id |
| `panel_water.tsv`, `panel_zoom.tsv` | decided | detail panels drawn with Overture's water, or with a closer zoom and Overture's coast (a floor for every card too small to read with no useful panel, and Overture's reefs for the atolls) |
| `disputed_cards.tsv`, `ice_shelf_cards.tsv`, `outlying_cards.tsv`, `panel_ring_cards.tsv`, `frame_clip_cards.tsv`, `frame_ring_cards.tsv`, `overlay_above_cards.tsv`, `locator_floor_cards.tsv`, `zone_hole_countries.tsv`, `gap_lake_countries.tsv`, `claimed_ground_countries.tsv`, `odd_tile_maps.tsv`, `weak_panel_cards.tsv`, `archipelago_sea_countries.tsv`, `sea_tint_cards.tsv`, `zone_border_maps.tsv` | measured | the cards (or countries, or question maps) a map rule changes - disputed areas and border lines, Antarctica's ice shelves, outlying parts and the locator, detail-panel rings, cut panel frames, the ring drawn where a detail frame would be smaller than it or the panel no finer than the map, lines above the highlight redrawn on a shared map's overlay, the locator widened to at least 1.5 times the main map, zone holes filled as internal water, parent-gap rows a lake covers whole, ground a country's units draw but it does not hold drawn grey on their siblings, the question maps where a card odd one out on its tile moves, detail panels declined as no finer than 1.5 times the map and ringing nothing, the archipelagos whose subdivision cards tint their country's sea, the cards whose main map is drawn without the sea tint because the tinted waters take more than 70% of its edge, and the cards and question maps that gain a line from the maritime borders of the zones no country card holds; the list decides which cards the rule applies to |

**The work itself**

| file | kind | holds |
|---|---|---|
| `questions.tsv` | bookkeeping | open and settled questions on a card's field, with the candidates and the verdict |
| `research.tsv` | bookkeeping | rows a reader flagged for a deeper pass, or as a unit no longer current |
| `imported.tsv` | bookkeeping | every card field an import or a rule fill wrote; the coverage report counts these as imported, not checked |
| `status.toml` | bookkeeping | how complete each country's fields are declared to be, per field group |
| `second_level_planned.tsv` | bookkeeping | the second-level subdivisions planned and not yet built: each unit's ISO 3166-2 code where the register codes the tier, its country, its name as the source gives it, its Wikidata item and the first-level card it lies in; no card is built from a row |
| `pcgn_bad_rows.tsv` | bookkeeping | rows of the PCGN Toponymic Factfiles known to be wrong (an error in the factfile or in reading it), which the generator skips |
| `unit_types.tsv` | bookkeeping | retired (2026-09-19) and frozen: the early research on what English calls each country's unit types; a card's `category` cell now decides |

**Where the fetched files come from**

| file | kind | holds |
|---|---|---|
| `fetch_list.tsv` | generated | every map data file a deck build reads, boundaries, coasts and waters: its address, size, SHA-256, dataset and licence, and how it is got: `url` (a download), `member` (a file inside a listed zip) or `hand` (a person downloads it from the page named) |
| `pictures.tsv` | generated | every flag and emblem the cards use: its address, size and SHA-256, the page it is from, its licence and its credit, and how it is got: `url` (a download; a Wikimedia file also has the time of the `version` used), `cut`, `cut-small`, `cut-plain`, `cut-field` or `disc` (a piece cut out of the picture at the address; `cut-field` leaves out the flag's plain field around an emblem), `page-disc` or `page-cut` (a disc, or a piece without the white paper around it, cut out of the one picture on the page of a PDF that the address names as `#page=N`) or `own` (the file is in `redraws/`). Where Wikimedia Commons has replaced a file since, the version listed is only in the file's history, which Commons' robots.txt closes to tools, so a person downloads it |
| `redraws/` | generated | the pictures this project drew or put together itself, which nobody else has: most are our own redraws, under CC0; the others are cut, cleaned up or composed from free files. `pictures.tsv` gives each one's licence, credit and recipe |
| `mirrors/` | generated | the indexes of the pages, pictures and recordings the project keeps copies of: address, hash, revision and title, and why each was kept. The copies themselves are not published, nor is the index of Flags of the World's pictures. `needed` says `build` where a deck build opens the file and `cited` where a table here cites the page |

The same holds for a recording in `mirrors/audio/sources.tsv` whose file Commons has replaced: a person downloads the
version listed from the file's history.

The generated files are written by a generator tool and never edited by hand. They have no byte-order mark, and a mirror's addresses, titles and credits are as their source gives them.

All `.tsv` files are tab-separated UTF-8 with a byte-order mark, one row per line; `status.toml` is TOML.

### Reading `#why`

Each `#why` cell holds one entry per field, `field: reason`, separated by `;;`. A reason says what the value is,
which sources say so and what each gave, and the rule that decided it. Rules are cited by name and date, such as
*"the none-found convention of 2026-09-30"* or *"the Saba ruling"*. **[RULES.md](RULES.md) holds every rule the
tables follow**, and its index lists every name a cell uses.

A reason names its sources by cite:

- `wiki:en:266098@1371056481` - English Wikipedia, page id 266098, revision 1371056481
  (`https://en.wikipedia.org/w/index.php?oldid=1371056481`);
- `web:<16 hex>` - a stored snapshot of a web page; the page's URL usually follows it;
- `geonames:<id>`, `overture:<id>` - a GeoNames feature, an Overture Maps feature;
- `data:<16 hex>` - the deck generator's read of the boundary datasets named for that row, as compared on a given
  day: reproducible from those datasets, and not itself published.

Text in backticks after a cite is a quotation from that source.

## Quotations

- Quotations of pages that are not openly licensed (government sites, news and other websites, FOTW Flags Of The
  World) are cut to their first 25 words, marked `…`; the full text is in the stored snapshot the cite names.
- `#name` is a row label for people reading the file (often GADM's name for the unit); no build reads it.

## Licence

The tables as a database are under the **Open Database License (ODbL) 1.0**, and their contents under **CC BY-SA
4.0** (see [LICENSE](LICENSE)), Copyright (c) 2026 Jens Nordmark. In short: you may copy, change and build on them,
including commercially, if you credit this project and the sources below and share what you make from them under
the same terms.

Not covered: quotations of pages that are not openly licensed (government sites, news, other websites) and of
FOTW Flags Of The World's text are included as quotation, each with its source named; they are not ours to
license. FOTW's text may be reused only unaltered and for non-commercial, non-political purposes
(https://www.crwflags.com/fotw/flags/disclaim.html).

Each picture in `redraws/` is under the licence its row in `pictures.tsv` names: CC0 for our own drawings, the source
picture's licence for the others. The pictures `pictures.tsv` only points to are not in this repository, and each
keeps its own terms.

## Sources and their terms

Each value's `#why` names its sources. Reuse of the tables must carry these attributions:

- **Wikipedia and Wiktionary** - quotations from the revisions cited, by their contributors, under CC BY-SA 4.0.
- **OpenStreetMap**, via the Overture Maps Foundation - capital points (`capital_points.tsv` rows sourced
  `overture`, `capitalCoord` values citing `overture:`) and names: © OpenStreetMap contributors, ODbL 1.0,
  https://www.openstreetmap.org/copyright.
- **GeoNames** - capital points and names: GeoNames (https://www.geonames.org/), CC BY 4.0. Its robots.txt closes
  it to every tool, so the dump is downloaded by hand.
- **PCGN Toponymic Factfiles** - Contains public sector information licensed under the Open Government Licence
  v3.0 (https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
- **OCHA Common Operational Datasets (COD-AB)**, via HDX - CC BY-IGO.
- **World Bank Official Boundaries** - CC BY 4.0.
- **geoBoundaries** - names from each country's file, under that file's licence (CC BY, CC BY-SA, ODbL or public
  domain), https://www.geoboundaries.org/.
- **Marine Regions**, Maritime Boundaries v12 - zone ids and names in `disputed_seas.tsv`, CC BY 4.0.
- **UN M49**, the Standard country or area codes for statistical use, by the United Nations Statistics Division -
  `m49.tsv`, the regions and codes as the Division publishes them, kept as a table of facts
  (https://unstats.un.org/unsd/methodology/m49/overview/); the UN's terms of use govern its website
  (https://www.un.org/en/about-us/terms-of-use). <!-- D8: ruled 2026-11-16 by Jens Nordmark (@nordmarj) -->
- **Wikidata** - CC0. **Natural Earth** - public domain.
- **GADM** - unit codes (GID_1) as keys, and a few names and type words quoted as evidence; GADM's data itself is
  not included (https://gadm.org/).
- **ISO 3166** - codes as identifiers.
- **Geography Stuff I Wanna Know** by AlmePond (https://github.com/AlmePond/Geography_Stuff_I_Wanna_Know) - the
  Anki deck that inspired this one and served as its model: its note schema and its design. It is also a minor data
  source: the first values were imported from it, and it is credited on the few values that still rest on it alone
  (some pronunciations and a capital name that no other stored source gives), each citing the deck in its reasons.
  <!-- D10: ruled 2026-11-16 by Jens Nordmark (@nordmarj) -->


## Reporting an error

Open an issue naming the card's code, the field, what it says, what it should say, and a source.
