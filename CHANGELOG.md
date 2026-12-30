# Changelog

What changed in the OnlyWorlds standard, newest first. The version is in [`VERSION`](VERSION); the files for each version are in [`schema/`](schema/). A change that tools must react to goes through the Council as a motion; editorial fixes (descriptions, typos, constraints that never matched their intent) are made directly and listed here.

Tools usually read the standard through [schema-dist](https://github.com/OnlyWorlds/schema-dist), whose releases say which version of the standard each one carries.

## 00.34.02 (2026-12-30)

Editorial: seventeen descriptions that explained another field than their own, or left out the unit; no field, type or link changed.

- **Ability**: `prevalence` reads "How widely the ability is known or practiced, among whom, and how it has spread"; `tradition` reads "The school, custom, or teaching, as a construct, in which this ability is practiced"; `systems` reads "Frameworks, magical or otherwise, that the ability is associated with".
- **Character**: `reputation` reads "How the character is seen: what others say and think of them, by whom and where".
- **Collective**: `disposition` reads "Usual temper and attitude of the collective, and how steady or volatile it is".
- **Construct**: `end_date` reads "The point in time when the construct ceased to function or lost its meaning, in the world's time unit (World time_basic_unit)".
- **Creature**: `status` reads "Current condition or situation of the creature".
- **Event**: `start_date` reads "Date on which the event began, in the world's time unit (World time_basic_unit)"; `end_date` reads "Date on which the event concluded, in the world's time unit (World time_basic_unit)"; `constructs` reads "Concepts, systems or other constructs relevant to the event".
- **Location**: `founding_date` reads "Date on which the location was founded, established, or designated, in the world's time unit (World time_basic_unit)"; `governing_title` reads "Title of the office that governs the location, assigned by its primary power".
- **Marker**: `zone` reads "Zone that this marker helps to define".
- **Relation**: `intensity` reads "Strength of the relation, on a relative scale of 0 to 100".
- **Species**: `communication` reads "How members of the species typically communicate"; `traits` reads "Traits associated with the species".
- **Zone**: `principles` reads "Constructs at work within the zone, upon it, or through it".

## 00.34.01 (2026-11-13)

Editorial: one description sharpened, no field changed; and three description fixes of 2026-11-03, listed here late.

- **Map**: `hierarchy` now reads "Orders the maps that stand side by side (floors, decks, layers): the maps with the same parent_map; without one, the maps of the same location; without either, the maps of the world itself. Lower is deeper or earlier. Nesting is said by parent_map and location, not by this number", where it read "An integer to order or group the maps that share a parent; how a tool reads it is the tool's own". The number is the order among sibling maps and nothing more: a bakery's cellar, ground floor and first floor are three maps of one location, side by side, and the number puts them in order; which map sits inside which is said by `parent_map` and `location`, which a tool walks for depth. A tool that read the number as a nesting level reads the tree instead; the values worlds hold stay as they are.
- Made on 2026-11-03 under 00.34.00 and not listed then: **Event** `constructs` reads "Concepts, systems or built entities relevant to the event" (no Event field links a Law, so the old "laws" named nothing); the seventeen date and duration fields that are measured in world time (Ability `duration`, Character `birth_date`, Collective `formation_date`, Construct `start_date`, Creature `birth_date`, Institution `founding_date`, Law `date`, Narrative `start_date` and `end_date`, Phenomenon `duration`, Relation `start_date` and `end_date`, Species `life_span`, Title `grant_date` and `revoke_date`, Zone `start_date` and `end_date`) say "in the world's time unit (World time_basic_unit)" one way, as the length fields name `length_unit`; and **Map** `hierarchy` gained the words this entry replaces.

## 00.34.00 (2026-11-01)

Additive: Location gains one field; nothing else changed. A motion the Council passed.

- **Location**: `vehicle` (single link to an Object, in Setting beside `parent_location`): The Object this place is the inside of: a ship, a train, an airship, a walking city, a station that moves. Set it when the place moves with the thing; a place inside another place uses parent_location instead. A ship, a train or a walking city is two elements: the Object (made, owned, traded, standing at a dock by its `location`) and the Location one can be inside (its rooms under it by `parent_location`, its own Map). Until now nothing linked the two. A reader finds where a place is by `parent_location` first; if that is empty, by `vehicle` and then that Object's `location`; it repeats until a place has neither, and stops when it meets a place a second time. One place names one vehicle. A Location with both fields set reads by `parent_location`. Tools that wrote the convention (`x_vehicle` on the Location, `x_interior` on the Object) move the Location's value into `vehicle`.

## 00.33.00 (2026-10-22)

Additive: Zone gains one field; nothing else changed.

- **Zone**: `shape` (string, in Scope beside `role`): How the zone's markers are joined: polygon (a closed area: the last marker joins the first) or line (an open path, drawn in marker order). Lowercase. Empty, absent, or any other value means the shape is not stated, and a reader draws a polygon. Until now the shape had no home in the standard and every tool guessed from the markers or a supertype word; a writer that places markers writes `shape`, and a reader that meets no value draws the area it drew before. (Skeld, on Titus's word, 2026-10-22; the reasoning in the zone-shape motion text.)

## 00.32.02 (2026-10-20)

Editorial: two descriptions sharpened, no field changed.

- **Narrative**: `start_date` now reads "Date when the narrative is first told or recorded, measured in world TIME units; the span it recounts lives on its events", and `end_date` "Date when the narrative stops being told, measured in world TIME units; empty while it is still told", where both read "Date when the narrative begins/ends". A story is known once it is told, so a tool that shows a Character what she knows as of a date can trust these fields; the time a story covers is its events' own dates.

## 00.32.01 (2026-10-20)

Editorial: a description sharpened, no field changed.

- **Event**: `characters` now reads "Characters who know about the event: they were present, aware of it, or involved in it", where it read "Key characters relevant to the event". A Character only mentioned in an event (discussed, not there) is linked from a Narrative's `characters` or named in the text instead, so a tool that shows a Character what it knows can trust this field. Narrative's `characters` stays as it was: the people a story is about.

## 00.32.00 (2026-10-10)

- **World**: `created_at`, `updated_at` and `public_read` join the definition. Every reader already saw them on the wire. `api_key`, `user` and `version` leave the definition: they were leftovers from v1 that describe a platform, not a world. Nothing for a tool to react to, because the v2 API never served the removed keys and the added ones are optional.
- **Id** (2026-10-12, editorial): the description now matches what the platform does. An id is a UUID: new ids are minted as uuidv7, and ids minted earlier as uuidv4 stay valid.

## 00.31.00 (2026-10-09)

- **World**: `length_unit`, `mass_unit` and `distance_unit` say which units the world's numbers are in.

## 00.30.02 (2026-10-08)

- Only a name and an id are required on an element. The world comes from the key, not from the element.
- **Pin, Marker**: their required lists are gone. A pin without a map is a real pattern in apps, and the API never enforced them.
- Descriptions corrected: Location's `rival` and `partner` read singular (they are single links), Pin's `element` describes the link instead of platform storage, and Marker's `order` says what happens without it. Relation's duplicate `events` declaration is removed.

## 00.30.01 (2026-07-29)

Editorial: nothing was added, removed or retyped.

- `maximum: 0` was removed from 26 fields. It was meant as "no maximum", but in JSON Schema it means "may not exceed zero". Leaving it out already means unbounded.
- `minimum: 0` was added where a field had a ceiling and no floor: Character's six personality scores, Relation's `intensity` and Species' `aggression`. Trait's modifiers keep their negative range on purpose.
- Ability's `potency` gained `minimum: 0` (it already had a maximum of 100).
- Construct's `relations` and Event's `languages` had their descriptions nested inside `items`, where readers could not see them; they were moved up onto the field.
- Five description typos were fixed (the docs site had already corrected them by hand).

## Earlier

- **2025-12-09**: the **Zone** type, and an `order` field on Marker. Both were added while the version still read 00.30.00.
- **00.30.00 (2025-07-09)** and before: see the [commit history](https://github.com/OnlyWorlds/OnlyWorlds/commits/main).
