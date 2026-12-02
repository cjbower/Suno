# Reviewed Demo Collections Assessment (Mass Order, 34th OT, 1776~2026)

**Status:** Documentation record. Provisional. Records one founder-approved preferred source clip (The Nicene Creed; see the Mass Order section). Otherwise not an approval, assignment, disposition, registry entry, or catalog record.
**Recorded:** 2026-11-30
**Owner:** Demo Intake and A&R (see [Demo Intake and A&R](README.md))
**Founder review:** Completed, per the founder. Reviewer identity, review date, written grades, and audio-audition details are not recorded here and remain UNKNOWN in this repository.
**Inventory source:** [suno-song-workspace-inventory-2026-11-24.csv](../suno-song-workspace-inventory-2026-11-24.csv) (captured 2026-11-24; line numbers are physical file lines, header on line 1).
**Companion record:** [33rd OT Demo-Set Assessment](33rd-ot-demo-set-assessment-2026-11-30.md) remains the authoritative, unmodified record of the 33rd OT review.

## Purpose

Preserve the founder's completed review of three further collections (Mass Order, 34th OT, 1776~2026), reconcile each reviewed song against the inventory, and map each composition to an approved artist, a provisional candidate, or an unresolved artist role. This phase is documentation only.

## Where this record lives

The demo-intake folder already holds the process standards and the 33rd OT assessment. [`demos.yaml`](../../catalog/metadata/demos.yaml) and [`demo-reviews.yaml`](../../catalog/metadata/demo-reviews.yaml) are schema-bound to `demo_id` records, and registering these songs there would create demo records, set review states, and imply dispositions. The schemas have no fields for collection-level assessment, candidate artist-role mapping, or evidence-class labelling, so this phase makes no registry change. A separate metadata-design phase is recommended (see the end of this record). No competing source of truth is created: this file is a sibling of the 33rd OT assessment in the same location, and neither replaces the registries.

## Evidence classifications

| Label | Meaning |
|---|---|
| INVENTORY_VERIFIED | Read directly from the inventory CSV. Verifies only that the record and value exist in the inventory. |
| SCREENSHOT_VERIFIED | Displayed in a Suno interface screenshot supplied by the founder and reported to this phase. The screenshots are not stored in the repository and were not inspected by the agent writing this record. |
| FOUNDER_REPORTED | Stated by the founder and not independently verified. |
| PROVISIONAL_INTERPRETATION | A working reading, role label, or inference. Not approved and not a fact. |
| UNKNOWN | Not established. Do not infer. |

No evidence type is promoted into another. The inventory `style` value is labelled **Inventory style field**; its relationship to the exact original Suno prompt is UNKNOWN.

**Real-artist and song references** (for example Fontaines D.C., "Starburster", Nirvana "Teen Spirit", Pearl Jam) record historical creator intent or listening comparison only. They do not authorize copying protected recordings, melodies, lyrics, voices, personas, arrangements, production signatures, or other distinctive expression.

## How inventory matching was done

Titles were searched case-insensitively, with diacritics folded, and with allowance for truncation, regenerated pairs, and retitled ("Remastered") records. All matched records are listed. Where the screenshot supplies model and duration, a record is flagged as a **metadata-correspondence candidate** when its model equals the screenshot model and its duration, with fractional seconds truncated (not rounded), equals the screenshot duration. That truncation convention is itself an inference: it holds for every candidate below, but rounding would give different displays. A candidate is PROVISIONAL_INTERPRETATION, not a verified identification, and **no preferred clip is selected**: preferred clips need founder evidence. Similarly titled records are not merged. Every matched record's song-page URL is present and equals `https://suno.com/song/<Song ID>` (checked for each record).

**Scope of "High", "medium-high" and "medium" in record-match ratings.** These ratings express confidence in title, model, and duration metadata correspondence between a screenshot-displayed song and an inventory record. They do not mean that a preferred clip was selected, that the audio identity was verified, that a parent/variation relationship was verified, or that the exact reviewed recording was conclusively identified. (The separate "Confidence: High" on artist mappings is a provisional judgment about artist fit, not a record-match rating.)

The inventory has no collection, playlist, or tag field. Playlist and collection membership of every record is therefore UNKNOWN from the inventory; the screenshots are the only source for it.

## Mass Order

Collection name "Mass Order": SCREENSHOT_VERIFIED, from a founder-supplied screenshot. The screenshot file is not retained in the repository. The founder supplied both the screenshot and the listening interpretation recorded below; the interpretation is FOUNDER_REPORTED and is a separate item from the screenshot-verified metadata.

### The Nicene Creed

#### Screenshot-verified metadata (SCREENSHOT_VERIFIED)

- Collection: Mass Order; title: The Nicene Creed
- Model: V6-WILD; duration: 2:57
- Suno-displayed genre: Indie
- Positive rating selected
- Playlist displayed as created November 16, 2026

#### Inventory records (INVENTORY_VERIFIED)

Exact-title records: 10 (lines 6164, 6165, 6195–6202). Retitled "The Nicene Creed (Remastered)" records: 2 (lines 6193, 6194). Total 12; none merged.

| CSV line | Song ID | Inventory title | Workspace | Created (UTC) | Model | Duration (s) | Displays as |
|---:|---|---|---|---|---|---:|---|
| 6164 | `2e6b5fbc-af26-4f8a-aba9-700c802f58b9` | The Nicene Creed | Faith | 2026-11-17T19:43:17.039Z | v6 | 177.24 | 2:57 |
| 6165 | `97b13a61-9e89-413a-9c5f-88b13b6aeb6f` | The Nicene Creed | Faith | 2026-11-17T19:43:17.039Z | v6 | 183.12 | 3:03 |
| 6195 | `d2dd3165-188c-4bae-933b-cef41a2d2664` | The Nicene Creed | Faith | 2026-11-16T07:10:15.993Z | v6 | 192 | 3:12 |
| 6196 | `c5a57a29-f53a-4f5a-bc84-afc62ee72bab` | The Nicene Creed | Faith | 2026-11-16T07:10:15.993Z | v6 | 208.48 | 3:28 |
| 6197 | `d275e23b-5056-46ec-a8a7-1a63ca0e1d2a` | The Nicene Creed | Faith | 2026-11-16T06:58:05.242Z | v6-wild | 177.88 | 2:57 |
| 6198 | `75acae41-0f68-496f-8a7d-dacb81f87233` | The Nicene Creed | Faith | 2026-11-16T06:58:05.242Z | v6-wild | 147 | 2:27 |
| 6199 | `307c9fef-c035-4b5b-b518-96db26c042a2` | The Nicene Creed | Faith | 2026-11-16T06:51:36.605Z | v6-wild | 142.56 | 2:22 |
| 6200 | `8518f796-1c06-4299-b0d3-c1eeeb7e193e` | The Nicene Creed | Faith | 2026-11-16T06:51:36.605Z | v6-wild | 139.8 | 2:19 |
| 6201 | `2cb5d83a-7273-4c7d-8fcf-2221c5630a64` | The Nicene Creed | Faith | 2026-11-16T06:48:36.313Z | v6-wild | 223.76 | 3:43 |
| 6202 | `1d768bef-2f3b-4647-98a7-9d7ec82ae1ee` | The Nicene Creed | Faith | 2026-11-16T06:48:36.313Z | v6-wild | 142.84 | 2:22 |
| 6193 | `55959db4-5ebc-4c0d-9583-022f51876c57` | The Nicene Creed (Remastered) | Faith | 2026-11-16T07:20:20.890Z | v6 | 208.48 | 3:28 |
| 6194 | `e9478eb8-203c-4024-a684-7ae97a77d7cd` | The Nicene Creed (Remastered) | Faith | 2026-11-16T07:20:20.890Z | v6 | 208.48 | 3:28 |

**Metadata-correspondence candidate (PROVISIONAL_INTERPRETATION):** line 6197 (`d275e23b-5056-46ec-a8a7-1a63ca0e1d2a`) is the only Nicene Creed record that is both `v6-wild` and 2:57. Match confidence: medium-high. Other `v6-wild` records display as 2:27, 2:22, 2:19, 3:43 and 2:22; other records at 2:57 are `v6`. Its pair partner (line 6198, same timestamp) displays as 2:27 and is not the screenshot's song. The identification is not verified. The preferred source clip was later recorded as founder-approved; see the next subsection. This candidate note is kept as the reconciliation trail.

#### Founder-approved preferred source clip

- Preferred source status: **Approved**
- Preferred Suno song ID: `d275e23b-5056-46ec-a8a7-1a63ca0e1d2a`
- Founder approval: explicit (FOUNDER_REPORTED)
- Founder approval date: 2026-12-01 (repository-work date from the system clock)
- Inventory identity (INVENTORY_VERIFIED): CSV line 6197; exact title "The Nicene Creed"; model v6-wild; duration 177.88 seconds; created 2026-11-16T06:58:05.242Z; workspace Faith; song URL https://suno.com/song/d275e23b-5056-46ec-a8a7-1a63ca0e1d2a
- Local audio: NOT_FOUND. No local audio file for this song exists in the repository.
- Download status: Not performed.
- Artwork status: Not approved. No artwork is selected or approved for this song.
- Upload authorization: Not granted. This approval does not authorize upload, release, distribution, publication, rendering, or any Suno change.
- Scope: this decision selects a source clip only. It does not change the artist mapping (Fortitudo remains a strong candidate pending reconciliation), does not resolve technical parent/variation or remaster relationships, and does not select a preferred clip for any other song.
- The other eleven candidate records in the table above are preserved unchanged, including the two "(Remastered)" records (lines 6193 and 6194). None is merged or superseded.

#### Inventory style field (INVENTORY_VERIFIED text; relationship to original prompt UNKNOWN)

- Line 6197 (and 6198): "intense, indie, straight male vocals without many effects, fontains, d.c. post punk starburster, raw guitar with riffs, driving bass, electric keyboard with instrumental parts."
- Line 6195/6196: "intense, indie, male vocals, fontains, d.c. post punk starburster, longer introduction, instrumental parts, extended ending"
- Lines 6199/6200: "intense, indie, male vocals, fontains, d.c.  post punk starburster"
- Line 6201/6202: "A tense art-rock track built on two repeating minor chords, with post-punk pulse and jagged dance-punk energy. Dry, close-miked drums drive …" (truncated here; full text in the CSV)
- Lines 6164/6165: "Dark lo-fi folk, intimate solo male vocal in English with passionate, plainspoken delivery over fingerpicked acoustic guitar; smooth, rounde…" (truncated here; full text in the CSV)
- Lines 6193/6194: "indie, post punk"

#### Founder-reported original intent and assessment (FOUNDER_REPORTED)

- Intended as punk / post-punk; the result was an intense indie post-punk song
- Direct male lead vocal with minimal effects
- Raw electric guitar with prominent riffs; driving bass
- Electric keyboard with dedicated instrumental passages
- Restless momentum
- Fontaines D.C. and "Starburster" are historical creator-intent references only

The founder's description resembles the Inventory style field text at line 6197. The resemblance does not make that field the original prompt and does not make any founder-reported item inventory-verified.

#### Provisional artist mapping (PROVISIONAL_INTERPRETATION)

- Artist: **Fortitudo** (approved identity; see [artists/fortitudo/](../../artists/fortitudo/README.md))
- Confidence: High. Status: strong candidate pending inventory reconciliation. The candidate match above is a first reconciliation step, not its completion.
- Rationale: declarative source material, raw post-punk instrumentation, minimally processed male vocal, driving rhythm section, and conviction align with Fortitudo's approved punk / hardcore / post-punk identity.
- This is not an assignment. Fortitudo's identity records, voice, and catalog entries are unchanged, and no voice is assigned.

#### Unknown for this song (UNKNOWN)

Original and exclusion prompts; lyrics; parent/variation relationships among the records; direct audio and image references; Mass Order playlist membership of any specific record; full model version; whether the "(Remastered)" records are derived from the exact-title records.

## 34th OT

### I Fear No Evil

#### Screenshot-verified metadata (SCREENSHOT_VERIFIED)

- Collection: 34th OT; title: I Fear No Evil
- Model: V6-MINI; duration: 2:28
- Suno-displayed style: Nirvana Teen Spirit
- Positive rating selected
- Playlist displayed as created November 17, 2026

#### Inventory records (INVENTORY_VERIFIED)

Exact-title records: 2 (lines 6210, 6211). Retitled "I Fear No Evil (Remastered)" records: 2 (lines 6166, 6167). Total 4; none merged.

| CSV line | Song ID | Inventory title | Workspace | Created (UTC) | Model | Duration (s) | Displays as |
|---:|---|---|---|---|---|---:|---|
| 6210 | `270d669f-a899-410a-a534-c441f715e2c9` | I Fear No Evil | Faith | 2026-11-16T00:27:10.433Z | v6-mini | 147.2 | 2:27 |
| 6211 | `0fcb5576-ce3d-4a2b-bce7-6424424d413b` | I Fear No Evil | Faith | 2026-11-16T00:27:10.433Z | v6-mini | 148.36 | 2:28 |
| 6166 | `842d7101-31ba-4548-b292-28d98752e483` | I Fear No Evil (Remastered) | Faith | 2026-11-17T17:21:02.864Z | v6 | 148.36 | 2:28 |
| 6167 | `c9b89f2b-763c-4308-b8fb-398a4defe85b` | I Fear No Evil (Remastered) | Faith | 2026-11-17T17:21:02.864Z | v6 | 148.36 | 2:28 |

**Metadata-correspondence candidate (PROVISIONAL_INTERPRETATION):** line 6211 (`0fcb5576-ce3d-4a2b-bce7-6424424d413b`) is the only record that is both `v6-mini` and 2:28. Match confidence: medium. The pair partner (line 6210) displays as 2:27. The two "(Remastered)" records share the 148.36-second duration of line 6211 but are `v6`, not `v6-mini`; whether they are derived from it is UNKNOWN. The Inventory style field on all four is "Nirvana teen spirit".

#### Founder-reported original intent and assessment (FOUNDER_REPORTED)

- Intended as a Nirvana-sounding punk / grunge treatment; "Teen Spirit" is historical creator-intent shorthand only
- The finished result kept grunge as its dominant character; Pearl Jam-like qualities were noticeable
- The output moved from a punk edge toward broader, heavier grunge

#### Provisional artist mapping (PROVISIONAL_INTERPRETATION)

- Artist: **After Ash** (approved identity; see [artists/after-ash/](../../artists/after-ash/README.md))
- Confidence: High. Status: strong candidate pending inventory reconciliation.
- Rationale: the recording supports After Ash's Pacific Northwest grunge lineage, darkness, threat, perseverance under pressure, defiance, and its "Still Here" emotional thesis.
- Not an assignment; After Ash's records and voice are unchanged.

#### Unknown for this song (UNKNOWN)

Preferred clip; original and exclusion prompts; lyrics; parent/variation relationships (including the "Remastered" records); direct audio and image references; 34th OT playlist membership of any specific record; full model version.

### El Señor es mi pastor

#### Screenshot-verified metadata (SCREENSHOT_VERIFIED)

- Collection: 34th OT; title: El Señor es mi pastor
- Model: V6; duration: 2:57
- Suno-displayed genre: Indie Pop Rock
- Positive rating selected

#### Inventory records (INVENTORY_VERIFIED)

Exact-title records: 2 (lines 6168, 6169). No inventory record titled "The Lord Is My Shepherd" or any other title containing "shepherd" was found, so the English treatment is not present in the inventory under that title (its existence under another title, or whether it was saved at all, is UNKNOWN).

| CSV line | Song ID | Inventory title | Workspace | Created (UTC) | Model | Duration (s) | Displays as |
|---:|---|---|---|---|---|---:|---|
| 6168 | `5c6b489d-8507-4323-aa23-98e08535e181` | El Señor es mi pastor | Faith | 2026-11-17T16:47:27.664Z | v6 | 160.88 | 2:40 |
| 6169 | `23fdf548-b495-4541-86db-61d76912ec4b` | El Señor es mi pastor | Faith | 2026-11-17T16:47:27.663Z | v6 | 177.6 | 2:57 |

**Metadata-correspondence candidate (PROVISIONAL_INTERPRETATION):** line 6169 (`23fdf548-b495-4541-86db-61d76912ec4b`) displays as 2:57; line 6168 displays as 2:40. Match confidence: medium-high. The pair's timestamps differ by one millisecond (…27.664Z and …27.663Z); no companion clip is missing.

#### Inventory style field (INVENTORY_VERIFIED text; relationship to original prompt UNKNOWN)

- Lines 6168 and 6169: "indie pop rock, indie post-punk, DC post-punk bass, palm-muted electric guitar, wiry lead guitar, octave bassline, tight live drums, analog tape saturation, spring reverb, gated snare, 2000s alt rock, explosive chorus, bittersweet nostalgia, midtempo drive, post-chorus lift"

This text matches the founder-reported production intent below.

#### Founder-reported origin and transformation (FOUNDER_REPORTED)

- An original English treatment titled "The Lord Is My Shepherd" received a Suno copyright block
- The source material was then translated into Spanish with Google Translate, as an experiment
- The resulting Spanish version became "El Señor es mi pastor"

**Boundary:** the copyright block is an observed platform event. It is not evidence that the underlying Psalm itself infringed copyright, and no copyright conclusion is drawn here.

#### Founder-reported production intent (FOUNDER_REPORTED)

Indie pop-rock; indie post-punk; D.C.-style post-punk bass; palm-muted electric guitar; wiry lead guitar; octave bassline; tight live drums; analog tape saturation; spring reverb; gated snare; 2000s alternative rock; explosive chorus; bittersweet nostalgia; midtempo drive; post-chorus lift.

#### Founder listening assessment (FOUNDER_REPORTED)

Spanish-language pop / alternative rock with some edge; not convincingly punk; female lead vocal; more pop and alternative than post-punk.

#### Provisional artist role (PROVISIONAL_INTERPRETATION)

- Unnamed Spanish-language female pop / alternative solo artist
- No current artist match. Candidate lane only; no name, voice, or biography is created.
- Not assigned to Fortitudo merely because the prompt requested post-punk.

#### Translation limitations (UNKNOWN items preserved)

- Exact English source version
- Exact source translation
- Human Spanish-language review
- Regional Spanish choices
- Adaptations made after translation
- Translation fidelity
- Preferred generation clip

This single experiment does not approve automated translation, a Spanish-language channel, or any translation workflow. Source-material, translation, and generator-rights review requirements in the [intake standard](intake-standard.md) still apply.

#### Other unknowns for this song (UNKNOWN)

Original and exclusion prompts; lyrics; parent/variation relationships; direct audio and image references; 34th OT playlist membership of any specific record; full model version.

## 1776~2026

### Collection (SCREENSHOT_VERIFIED)

- Collection: 1776~2026; five songs visible; created November 17, 2026
- Positive rating selected for all five visible songs

All inventory records listed below for this collection sit in the Patriotism-1776 workspace. Their creation timestamps (INVENTORY_VERIFIED, UTC) differ:

- CSV lines 8–11 are dated November 23, 2026.
- Carillon Ticonderoga and its same-timestamp partner (lines 6104–6105) are dated November 18, 2026.
- The older Names Stay Near and River Remembers records (lines 6142–6148) are dated November 18, 2026.

The founder-supplied screenshot (SCREENSHOT_VERIFIED; not retained in the repository) shows the playlist as created November 17, 2026. The screenshot date describes playlist creation; the inventory timestamps describe individual records. The repository evidence does not establish why some records postdate playlist creation, and no import, regeneration, retitling, addition, synchronization, or migration behavior is inferred. Time-zone handling is not established.

### Founder-reported structure (FOUNDER_REPORTED)

The top three Ticonderoga-titled compositions represent three separate intended artist identities. The shorter-titled songs are related versions belonging to the same intended identities as their corresponding Ticonderoga-titled songs. No technical parent/variation relationship is inferred; see the inventory reconciliation below.

### Screenshot-verified song metadata (SCREENSHOT_VERIFIED)

| Displayed title | Model | Duration | Suno-displayed style | Rating |
|---|---|---|---|---|
| Carillon Ticonderoga | V6-MINI | 4:24 | Dark Electronic Hip-Hop | Positive |
| Names Stay Near: Ticonderoga | V6-MINI | 3:28 | Acoustic Rap | Positive |
| The Names Stay Near | V6-MINI | 3:22 | Acoustic Rap | Positive |
| The River Remembers Ticond... (truncated on screen; full title FOUNDER_REPORTED as "The River Remembers Ticonderoga") | V6-MINI | 4:43 | Heavy Metal | Positive |
| The River Remembers | V6-MINI | 5:14 | Heavy Metal | Positive |

### Inventory records (INVENTORY_VERIFIED)

**Carillon Ticonderoga:** 1 exact-title record (line 6105). Its same-timestamp pair partner is line 6104, titled "Carillon" (same creation timestamp; a co-generated pair is verified, whether the retitle is a variation is UNKNOWN). The inventory also holds 10 records titled exactly "Carillon" and 34 titled "The Capture of Carillon" in Patriotism-1776; they are not merged and are not shown here.

| CSV line | Song ID | Inventory title | Workspace | Created (UTC) | Model | Duration (s) | Displays as |
|---:|---|---|---|---|---|---:|---|
| 6105 | `c7b5dc50-d324-42f5-9611-30fe44e0d1a5` | Carillon Ticonderoga | Patriotism-1776 | 2026-11-18T07:08:33.149Z | v6-mini | 264.72 | 4:24 |
| 6104 | `96dc1426-93af-4f7c-a089-a5a99498a1fb` | Carillon | Patriotism-1776 | 2026-11-18T07:08:33.149Z | v6-mini | 284.36 | 4:44 |

**Names Stay Near: Ticonderoga and The Names Stay Near:** 1 record with the Ticonderoga title (line 11) and 3 titled "The Names Stay Near" (lines 10, 6142, 6143). Lines 10 and 11 share a creation timestamp (a co-generated pair). Lines 6142 and 6143 are an earlier pair with the same title as line 10.

| CSV line | Song ID | Inventory title | Workspace | Created (UTC) | Model | Duration (s) | Displays as |
|---:|---|---|---|---|---|---:|---|
| 11 | `87f7bf66-ffc0-4572-9dbb-9367b0dd93c7` | Names Stay Near: Ticonderoga | Patriotism-1776 | 2026-11-23T17:28:52.899Z | v6-mini | 208.72 | 3:28 |
| 10 | `434cfd8c-4bee-47d3-8ba8-86a615c0836b` | The Names Stay Near | Patriotism-1776 | 2026-11-23T17:28:52.899Z | v6-mini | 202.36 | 3:22 |
| 6142 | `94c741d6-8e22-4b54-b874-07af3b021489` | The Names Stay Near | Patriotism-1776 | 2026-11-18T01:38:26.543Z | v6-mini | 218.2 | 3:38 |
| 6143 | `42b94920-c702-4642-8dc9-8bb34a9d04b7` | The Names Stay Near | Patriotism-1776 | 2026-11-18T01:38:26.543Z | v6-mini | 208.68 | 3:28 |

**The River Remembers Ticonderoga and The River Remembers:** 1 record with the Ticonderoga title (line 9) and 6 titled "The River Remembers" (lines 8, 6144–6148). Lines 8 and 9 share a creation timestamp (a co-generated pair). The Inventory style fields of the other "The River Remembers" records differ: lines 6144 and 6145 describe a dark acoustic folk-rock ballad, line 6148 a cinematic trip-hop piece, and lines 6146 and 6147 heavy metal.

| CSV line | Song ID | Inventory title | Workspace | Created (UTC) | Model | Duration (s) | Displays as |
|---:|---|---|---|---|---|---:|---|
| 9 | `a2f6f1c2-f13e-4eef-9f54-895350f296d7` | The River Remembers Ticonderoga | Patriotism-1776 | 2026-11-23T17:45:51.627Z | v6-mini | 283.96 | 4:43 |
| 8 | `282b6ef1-16e7-451b-b5b5-00b5dbb5d166` | The River Remembers | Patriotism-1776 | 2026-11-23T17:45:51.627Z | v6-mini | 314.76 | 5:14 |
| 6144 | `7524b453-6ca4-491f-9004-969e5cf36660` | The River Remembers | Patriotism-1776 | 2026-11-18T01:25:42.611Z | v6-mini | 239.92 | 3:59 |
| 6145 | `7bc834d0-5596-49c9-9805-ea219e98020d` | The River Remembers | Patriotism-1776 | 2026-11-18T01:25:42.611Z | v6-mini | 227.56 | 3:47 |
| 6146 | `8bfa0ebf-027a-4df9-b75c-470cc0e3fa45` | The River Remembers | Patriotism-1776 | 2026-11-18T01:13:28.032Z | v6-mini | 268.84 | 4:28 |
| 6147 | `57daf1e3-f34e-4cd1-99ae-615a3cca97af` | The River Remembers | Patriotism-1776 | 2026-11-18T01:13:28.032Z | v6-mini | 263.96 | 4:23 |
| 6148 | `a84cce07-c5b9-49fa-9421-29995cabfae4` | The River Remembers | Patriotism-1776 | 2026-11-18T00:00:21.974Z | v6-mini | 228.36 | 3:48 |

### Metadata-correspondence candidates (PROVISIONAL_INTERPRETATION)

"High" in the table below means high confidence in title, model, and duration metadata correspondence only. It does not mean a preferred clip was selected, audio identity was verified, a parent/variation relationship was verified, or the exact reviewed recording was conclusively identified.

| Displayed song | Candidate | Duration check | Confidence |
|---|---|---|---|
| Carillon Ticonderoga | line 6105, `c7b5dc50-d324-42f5-9611-30fe44e0d1a5` | 264.72 s displays as 4:24 | High (exact title, model, duration) |
| Names Stay Near: Ticonderoga | line 11, `87f7bf66-ffc0-4572-9dbb-9367b0dd93c7` | 208.72 s displays as 3:28 | High (exact title, model, duration; line 6143 has the same model and displayed duration but a different title, so it is not the screenshot's song on title evidence) |
| The Names Stay Near | line 10, `434cfd8c-4bee-47d3-8ba8-86a615c0836b` | 202.36 s displays as 3:22 | High (lines 6142/6143 display as 3:38 and 3:28, so they do not match) |
| The River Remembers Ticonderoga | line 9, `a2f6f1c2-f13e-4eef-9f54-895350f296d7` | 283.96 s displays as 4:43 | High (title match depends on the founder-reported full title) |
| The River Remembers | line 8, `282b6ef1-16e7-451b-b5b5-00b5dbb5d166` | 314.76 s displays as 5:14 | High (no other "The River Remembers" record is 5:14) |

No preferred clip is selected. The technical relationship between each shorter-titled and Ticonderoga-titled recording remains UNKNOWN; the inventory verifies only that lines 10/11 and lines 8/9 share creation timestamps.

### Inventory style fields (INVENTORY_VERIFIED text; relationship to original prompt UNKNOWN)

- Line 6105 (Carillon Ticonderoga): "Dark Electronic Hip-Hop, metallic bell hook over deep sub-bass, controlled 808 impacts and crisp snappy drums; modern album production with transparent compression, spacious interludes, extended intro and outro, and one-beat silences before drops; hushed, close-mic mid-baritone male rap with slight British accent, dry and roomy, audible breaths and human pauses, conversational and slightly melodic with minimal doubles; 128 BPM driving pulse, dark and reflective building to defiant, hopeful release."
- Lines 10 and 11 (identical): "Dark stripped acoustic rap, intimate close-miked deep male human voice with audible breaths and natural room tone, spoken-rhythmic cadence with forceful emphatic rises. Fingerpicked acoustic guitar alone, dry woody strings and occasional low strums; no percussion or electronic elements. Begin nearly bare, build intensity through denser picking and vocal conviction, pull back for a reflective bridge, finish with a stark decaying guitar. Realistic live-room recording, imperfect human phrasing, raw dynamic mix."
- Lines 8 and 9 (identical): "Heavy metal, down-tuned palm-muted guitar riffs, galloping kick and double-kick accents, muscular bass, dramatic tom fills, gritty male lead vocal with restrained narrative verses and soaring anthemic choruses. Preserve the historical storytelling and section arc: begin with sparse clean guitar and low percussion, add dense distorted riffs through each pre-chorus, hit broad harmonized guitar choruses, use a half-time bridge with a melodic lead-guitar solo, then a crushing final chorus and a stark decaying outro. Tight punchy drums, wide layered guitars, clear vocal-forward mix."

**Observation to preserve (not resolved here):** the founder reports the slight British accent as the vocal direction of the acoustic-rap artist (Names Stay Near: Ticonderoga). The Inventory style field for Carillon Ticonderoga (line 6105), not the Names Stay Near records, contains the phrase "slight British accent", and the Inventory style field for lines 10/11 does not. Which recording carries the accent in the audio, and whether the field text reflects the original prompt, are UNKNOWN. The accent is recorded only as founder-reported vocal performance direction. It is not copied from any real performer, and no ethnicity, nationality, biography, or appearance is inferred.

### Founder-reported intent and provisional roles

**Carillon Ticonderoga**
- FOUNDER_REPORTED: first and most original Ticonderoga concept; male lead voice; intended for rap / hip-hop; better understood as a solo artist, though backing musicians may be used; historical storytelling centered on Ticonderoga
- PROVISIONAL_INTERPRETATION: unnamed male solo artist; historical rap / hip-hop; secondary lane dark electronic hip-hop; narrative role: historical storyteller. Not assigned to the acoustic-rap artist or the heavy-metal band.

**Names Stay Near: Ticonderoga and The Names Stay Near**
- FOUNDER_REPORTED: acoustic rap; solo artist; lead vocal with a slight British accent; historical narrative and remembrance are central; the same intended artist for both titles
- PROVISIONAL_INTERPRETATION: unnamed acoustic-rap solo artist; direct narrative delivery; historical storyteller

**The River Remembers Ticonderoga and The River Remembers**
- FOUNDER_REPORTED: heavy metal; full-band identity; the style worked surprisingly well with the Ticonderoga historical material; the same intended band for both titles
- PROVISIONAL_INTERPRETATION: unnamed heavy-metal band; historical storytelling; distinct from Fortitudo unless future evidence supports combining them

### 1776~2026 artist-role map (PROVISIONAL_INTERPRETATION)

Three distinct identities, not merged merely because they share historical source material:

1. Unnamed dark electronic hip-hop solo artist: Carillon Ticonderoga
2. Unnamed acoustic-rap solo artist: Names Stay Near: Ticonderoga; The Names Stay Near; slight British accent as founder-reported vocal direction
3. Unnamed heavy-metal band: The River Remembers Ticonderoga; The River Remembers

### Unknown for the 1776~2026 songs (UNKNOWN)

Preferred clip for each song; original and exclusion prompts; lyrics; technical parent/variation relationships; direct audio and image references; playlist membership of any specific record; full model version; which recording carries the accent.

## Cross-collection artist-role map (PROVISIONAL_INTERPRETATION)

The 33rd OT rows summarize the [33rd OT assessment](33rd-ot-demo-set-assessment-2026-11-30.md), which remains authoritative for that collection (inventory IDs and evidence there are unchanged).

| Collection | Composition | Artist or role | Status |
|---|---|---|---|
| 33rd OT | Praise the LORD | Unnamed retro classic-rock / folk-rock identity | Unresolved role |
| 33rd OT | Blessed Are Those Who Fear the Lord | Provisional young solo alternative-pop / pop-rock candidate; working name Claire Reyes | Provisional, not approved or finalized |
| 33rd OT | The Victor on My Throne | After Ash candidate | Candidate for an approved identity |
| 33rd OT | Tree of Life | Unnamed acoustic indie / folk-alternative identity | Unresolved role |
| 33rd OT | Kingdom of Priests | Unnamed male-female Country / Americana duo with recurring acoustic backing band | Unresolved role |
| 33rd OT | How Sweet to My Taste | Unnamed electronic DJ / producer project with rotating fictional featured vocalists | Unresolved role |
| 33rd OT | Blessed Be the Lord, My Rock | Unnamed hard classic Southern-rock band | Unresolved role |
| Mass Order | The Nicene Creed | Fortitudo | Strong candidate pending reconciliation |
| 34th OT | I Fear No Evil | After Ash | Strong candidate pending reconciliation |
| 34th OT | El Señor es mi pastor | Unnamed Spanish-language female pop / alternative solo artist | Unresolved role; no current artist match |
| 1776~2026 | Carillon Ticonderoga | Unnamed dark electronic hip-hop solo artist | Unresolved role |
| 1776~2026 | Names Stay Near: Ticonderoga; The Names Stay Near | Unnamed acoustic-rap solo artist | Unresolved role |
| 1776~2026 | The River Remembers Ticonderoga; The River Remembers | Unnamed heavy-metal band | Unresolved role |

Fortitudo and After Ash are the only approved named identities implicated. "Claire Reyes" is a provisional working name, not approved; full name clearance has not been performed, and the surname is shared with the existing provisional roster artist Isabella Reyes. Every unnamed role is a description of a lane, not an identity.

## Boundaries

This record does not:

- alter any Suno record, or generate, remix, publish, distribute, or delete media;
- create final identities for unnamed roles, finalize Claire Reyes, or promote any candidate to the approved roster;
- assign voices, or create biographies, ages, appearances, ethnicities, or fictional histories;
- select a preferred clip for any song;
- treat the Inventory style field as a verified original prompt;
- authorize imitation of any real artist, recording, or composition;
- draw any copyright conclusion from Suno's block, or approve automated translation or a Spanish-language channel;
- change any YAML registry or schema, catalog record, or artist folder, or activate development, production, release, or distribution work.

The founder review gate in the [evaluation standard](evaluation-standard.md) still applies: classification and seed designation stay `UNKNOWN` until the founder reviewer, review date, and written evidence are documented. This record sets neither.

## Unknowns preserved across all collections

- Preferred clip for every song except The Nicene Creed (founder-approved source clip recorded in the Mass Order section)
- Exact original prompts and exclusion prompts
- Lyrics
- Technical parent/variation relationships
- Direct audio references and images
- Structured playlist membership for every collection (the inventory has no field for it)
- Full model version (the inventory records only the model label)
- Human Spanish review and translation fidelity for El Señor es mi pastor
- Whether "Remastered" and shorter-title records are true variants of the reviewed songs

Retrieving these needs the Suno interface or a configured Suno MCP (none is configured in this environment) or founder-supplied evidence.

## Recommended future metadata-design phase

A separate phase should decide whether the registries need fields for collection-level assessment, evidence-class labelling, candidate artist-role mapping, and candidate-to-record links before any registry entries are made for these songs. This phase makes no such change.

## Relationship to other records

- [Demo Intake and A&R](README.md), [intake standard](intake-standard.md), [evaluation standard](evaluation-standard.md), [disposition standard](disposition-standard.md), [demo-to-artist mapping](demo-to-artist-mapping.md): the governing process. No disposition is recorded here.
- [Demo and Audience Research Governance](../../docs/demo-and-audience-research-governance.md): assignment is never inferred from a positive review.
- [Artists index](../../artists/README.md), [Fortitudo](../../artists/fortitudo/README.md), [After Ash](../../artists/after-ash/README.md), [artist-roster/](../../artist-roster/): unchanged.
- [Real-Person Voice Consent and Rights Governance](../../docs/real-voice-consent-and-rights-governance.md): governs the real-artist references above.
- Under the [Human-Centered Knowledge Preservation Policy](../../docs/human-centered-knowledge-preservation-policy.md), this record is additive; nothing was removed or replaced.
