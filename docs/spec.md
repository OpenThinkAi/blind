# Spec and profile reference

blind passes two JSON documents between its roles:

- the **profile** (`.blind/profile.json`): statistics and short excerpts describing the corpus. It
  is the only thing a model ever sees.
- the **spec** (`.blind/spec.json`): what to blind and how. The analyst proposes it, you review and
  edit it, the engine applies it.

Both have a published JSON Schema in [`schema/`](../schema): `spec.schema.json` and
`profile.schema.json`. blind validates every spec and profile against them before using it,
whether you wrote it, the analyst wrote it, or it came from an earlier run. Validation is strict:

- **Unknown fields are rejected** on every object, at every level. A typo such as `treatmnet` is an
  error, never silently ignored.
- **Wrong types and out-of-range values are rejected** (a `confidence` of `1.5`, a `class` of
  `"manager"`).
- Every problem is reported with a path to it, for example
  `$.columns[2].treatment: must be one of "blind", "keep", "value", "drop", "redact", got "shred"`.
- Error messages show at most a short prefix of a rejected value, never the whole thing.

Field names are camelCase. All examples below are synthetic.

## Spec

```json
{
  "version": 1,
  "columns": [
    { "file": "staff.csv", "header": "Owner", "class": "person", "treatment": "blind", "confidence": 0.95, "source": "analyst" },
    { "file": "assets.xlsx", "sheet": "Servers", "header": "Status", "class": "vocabulary", "treatment": "keep", "confidence": 1, "source": "human" },
    { "file": "tickets.json", "jsonPath": "$.items[*].ref_code", "class": "unknown", "treatment": "value", "confidence": 0.4, "source": "analyst" }
  ],
  "entities": {
    "person": [{ "canonical": "Avery Quill", "aliases": ["A. Quill", "Quill, Avery", "Aves"], "parts": ["Avery", "Quill"] }],
    "org": [{ "canonical": "Example Widgets", "aliases": ["Example Widgets Ltd", "EXW"], "parts": [] }]
  },
  "patterns": { "ip": true, "email": true, "host": true, "guid": true, "mac": false, "phone": true, "address": true, "secret": true },
  "questions": [
    { "id": "q1", "text": "Values under ref_code look like internal project IDs. Hide them?", "options": ["blind", "keep"], "answer": null,
      "about": { "file": "tickets.json", "jsonPath": "$.items[*].ref_code" } }
  ]
}
```

The first five top-level fields are required; [`seen`](#seen) and [`redact`](#redact) are optional.

### `version`

Always `1`. Any other value is rejected.

### `columns`

One rule per table column or JSON key path. An array, possibly empty. Each rule:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `file` | string, non-empty | yes | Path of the file, as listed in the profile. Example: `"staff.csv"`. |
| `sheet` | string, non-empty | no | Worksheet name, for workbooks. Example: `"Servers"`. |
| `header` | string | one of `header` / `jsonPath` | Column header text. May be `""` for a blank header. Example: `"Owner"`. |
| `jsonPath` | string, non-empty | one of `header` / `jsonPath` | Key path, for JSON and JSONL. Example: `"$.items[*].ref_code"`. |
| `class` | `person` \| `org` \| `host` \| `email` \| `id` \| `location` \| `vocabulary` \| `secret` \| `unknown` | yes | What the values are. `vocabulary` means ordinary words that identify no one. `secret` means passwords, keys or tokens: under `blind` every non-empty value is written as `REDACTED`, as `redact` does, and the model analyst may not propose it with `blind` or `keep` (a reply that does is rejected). `unknown` means nobody could decide. |
| `treatment` | `blind` \| `keep` \| `value` \| `drop` \| `redact` \| `scan` | yes | `blind`: replace with a class-labelled pseudonym (`Person_BCF6` compact, `[Person A #BCF6]` readable; see [pseudonym styles](#pseudonym-styles)). `keep`: leave as written, apart from values blinded or removed elsewhere that recur in it (never a digits-only one in a kept number, amount or date; see [recurring values](#how-blind-apply-uses-the-spec)). `value`: replace with a neutral `Value` pseudonym. `scan`: keep the cell as written except for what the free-text scanner finds in it. `drop`: remove the column or key from the output. `redact`: write `REDACTED` in place of every non-empty value. Neither `drop` nor `redact` is recorded in the map, so neither can be revealed. The model analyst may not use `drop`, `redact` or `scan`: they come from `blind.toml` ([policy.md](policy.md#columns)) or from you. A column rule in the analyst's reply with one of them is dropped, not the reply: `blind plan` prints a note per dropped rule and that column is ruled as if the analyst had left it out (heuristic, then your `[[columns]]` rules, which may set them). The analyst also may not `keep` (or class `vocabulary`) an identifying column (an email, host, ID, address, phone or a column of names): that rule is dropped and noted the same way, and it may not turn a pattern off that the policy's classes call sensitive (it is turned back on and noted); `blind.toml` or you can do either. |
| `confidence` | number, 0 to 1 | yes | How sure the author of the rule was. Example: `0.95`. |
| `source` | `analyst` \| `human` \| `heuristic` \| `policy` | yes | Who wrote the rule: the model analyst, you, the built-in heuristics, or `blind plan` from a `[[columns]]` rule or `[keep]` term in `blind.toml`. |
| `joinWith` | string, non-empty | no | On a given-name column: the header of its surname column in the same CSV or TSV table. Each row's two cells are one person. See [first and last name columns](#first-and-last-name-columns). Needs `header`, class `person` and treatment `blind`. |

A rule sets exactly one of `header` and `jsonPath`; neither, or both, is an error. A `joinWith` that
names the column itself, a column already in another pair, or a surname column whose own rule is
not `person`/`blind` (or the undecided `unknown`/`value`) is an error too. Two rules for
the same column (same `file`, `sheet`, and `header` or `jsonPath`) are an error: keep one. A rule
with class `unknown` cannot use treatment `keep`: an undecided column never passes through
unchanged. To keep it, classify it (for example as `vocabulary`).

### `entities`

Names to find and replace in free text, grouped by class. An object whose keys are any of
`person`, `org`, `host`, `email`, `id`, `location`, `vocabulary` (not `unknown`); every key is
optional and `{}` is valid. Each value is an array of entities:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `canonical` | string, non-empty | yes | The one form every mention resolves to, and the input to the pseudonym. Example: `"Avery Quill"`. |
| `aliases` | array of non-empty strings | yes | Other ways the same entity is written: nicknames, misspellings, `Last, First`, acronyms, legal suffixes. Example: `["A. Quill", "Aves"]`. May be `[]`. |
| `parts` | array of non-empty strings | yes | Pieces that also refer to it on their own, such as a given name or surname. Example: `["Avery", "Quill"]`. May be `[]`. |
| `source` | `analyst` \| `human` \| `heuristic` | no | Who added it. `blind plan --from-audit` writes `"human"` on every entity it adds (see [below](#feeding-the-audit-back-into-the-spec)). The analyst cannot set it: a reply that does is rejected. |

### `patterns`

Shape detectors for free text. The first five keys are required, so turning a detector off is always an
explicit, visible choice. `true` means values of that shape are found and replaced. A key set in
the `[patterns]` table of `blind.toml` wins over the spec's value at apply and audit time (see
[policy.md](policy.md#patterns)); the spec file is not changed.

| Field | Type | Meaning |
|---|---|---|
| `ip` | boolean | IPv4 and IPv6 addresses, e.g. `192.0.2.10`. |
| `email` | boolean | Email addresses, e.g. `avery@example.com`. |
| `host` | boolean | Host names, e.g. `db01.example.com`. |
| `guid` | boolean | GUIDs, e.g. `123e4567-e89b-12d3-a456-426614174000`. |
| `mac` | boolean | MAC addresses, e.g. `00:00:5e:00:53:01`. |
| `phone` | boolean, optional | Phone numbers written with separators: North American (`(801) 555-0100`, `801-555-0100`, `801.555.0100`, `801 555 0100`, with an optional `+1` or `1`) and international with a leading `+` (`+44 20 7946 0958`). Replaced as an `Id` pseudonym, and every way of writing one number (and the same number in a table column) shares one pseudonym. A group separator may also be `/`, `?` (a dash a lossy 8-bit conversion mangled: `555?555?0104`) or a Unicode dash (U+2010 to U+2015). A bare run of 10 digits (or `1` and 10) is a phone only when it is NANP-valid (area code and exchange start 2-9) and the text around it vouches for it: a phone word within a few words before it (`phone`, `tel`, `cell`, `mobile`, `call`, `text`, `contact`, `ph`, `#`), or a parenthetical relation next to it (`Sam Sample (sister) 5555550100`); or it is a cell in a column or key whose other values are all phones. An accession, order or account number with no such context, a date, an amount or an id that merely contains digits is not a phone. A spec without this field has it on. `blind plan` turns it on when the policy calls `id` sensitive, which the default policy does. |
| `address` | boolean, optional | Street addresses in free text and in cells kept as text: a house number (1-6 digits, optionally a letter or `1/2`), an optional direction (`N`, `SW`, `North` ...), one to four capitalised street-name words (or an already-issued pseudonym token, in either style, or an ordinal such as `5th`) and a street suffix (`St`, `Street`, `Rd`, `Road`, `Ave`, `Avenue`, `Blvd`, `Boulevard`, `Ln`, `Lane`, `Dr`, `Drive`, `Way`, `Ct`, `Court`, `Cir`, `Circle`, `Pl`, `Place`, `Pkwy`, `Parkway`, `Hwy`, `Highway`, `Ter`, `Terrace`, `Trl`, `Trail`, `Loop`), then optionally a unit (`Apt 4`, `Unit 12`, `#3`) and `, City ST 12345` (or ZIP+4). The whole match, house number through ZIP, is one span and one `Loc_` pseudonym, so no number or suffix is left beside a token. Never matched: a street with no house number (`a car on Example Rd`), a measure, dose or time (`2 Tabs`, `10 Days`, `5 Units`, `3 doses daily`), a room, suite, bed or page number before the house number (`Room 12 Oak Way`), `Dr` as an honorific (`Dr Sample`), a lowercase street. A spec without this field has it off; `blind plan` turns it on when the policy calls `location` sensitive, which the default policy does. |
| `card` | boolean, optional | Payment card numbers: 13 to 19 digits, unseparated or grouped by spaces or dashes as 4-4-4-4, 4-6-5, 4-6-4 or 4-4-4-4-3, that start with a card prefix (4; 51-55; 2221-2720; 34, 37; 6011, 65; 35) **and** pass the Luhn checksum, so a 15-digit microchip number, an order or accession number and a random digit run are left alone. Written as `REDACTED`, never a pseudonym, and not recorded in the map; a whole cell that is a card number is redacted the same way in a column blinded by any rule. A spec without this field follows `secret`: on when `secret` is on. |
| `secret` | boolean, optional | Passwords, keys and tokens by their shape, and by a `password`, `key` or `token` in the same or the two sentences or turns before: `Tr0ub4dor&3`, an API key, `Example2031!` read out a turn after the password was mentioned. Written as `REDACTED`, never a pseudonym, and not recorded in the map. Product codes, versions, CamelCase words, doses, pseudonyms, hex hashes and ids are not matched; the rules are in [policy.md](policy.md#the-secret-pattern). A spec without this field has it off (`blind init` writes `secret = true` in `[patterns]`, which wins). `blind plan` turns it on when the policy calls `secret` sensitive, which the default policy does. |

### `questions`

Things the analyst could not decide and is asking you. An array, possibly empty. Each question:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `id` | string, non-empty, unique in the spec | yes | Stable handle, used with `blind plan --answer q1=blind`. |
| `text` | string, non-empty | yes | The question. Example: `"Values under ref_code look like internal project IDs. Hide them?"`. |
| `options` | array of 2 or more distinct non-empty strings | yes | The allowed answers. Example: `["blind", "keep"]`. |
| `answer` | one of `options`, or `null` | yes | Your answer; `null` while unanswered. |
| `about` | object: `file`, optional `sheet`, and exactly one of `header` and `jsonPath` | no | The column the question decides. While the question is unanswered, `blind plan` keeps that column `unknown`/`value`. Its options are then drawn from `blind`, `keep`, `value` and the class names. |

`blind plan --answer q1=<option>` records the answer and, for a question with `about`, rewrites
that column's rule as your decision (`source: "human"`, `confidence: 1`):

| Answer | Column rule becomes |
|---|---|
| `blind` | treatment `blind`, class unchanged (an `unknown` column gets `Value` pseudonyms) |
| `value` | treatment `value`; on an `unknown` column, treatment `blind`, so it is always pseudonymised |
| `keep` | treatment `keep`; an `unknown` column becomes `vocabulary` |
| a class name | that class, treatment `blind` if the policy calls it sensitive, otherwise `keep` |

A column has at most one question. The analyst's reply is rejected if two of its questions are
about the same column, and `--answer` refuses to answer either of two such questions in a
hand-edited spec until one is deleted.

`blind plan` asks one question itself (any analyst, model or not): about a column whose sample
values put a full name on each side of a comma (`Iris Halloway, Hugo Okonkwo-Lund`). blind never
splits a cell on a comma, so such a cell is one person written `Surname, Given` unless you say
otherwise. The question is `names-1` (then `names-2`, ...), with options `person` (each cell one
person) and `value` (each cell blinded whole as a plain value). If the cells hold two people,
separate them with `;` in the input instead: each person then gets their own stand-in (see
[cells of several people](#cells-of-several-people)). The apply report warns about such cells too.

### `seen`

Fingerprints of the document and transcript excerpts (outline entries, sample sentences, speakers,
sample lines) the analyst has already read: the first 16 hex digits of each excerpt's SHA-256
(lowercase; each entry must match `^[0-9a-f]{16}$`), sorted and unique. `blind plan` writes it; the analyst cannot. Delete an entry, or the whole field,
to have those excerpts sent again.

### `redact`

Secrets and card numbers to write as `REDACTED` wherever they occur: never a pseudonym, and not
recorded in the map. `blind plan --from-audit` adds one when a `pattern:secret` or `pattern:card`
leak (or any candidate of that shape) is accepted ([feeding the audit back](#feeding-the-audit-back-into-the-spec)).
The value itself is never stored: each entry is its length in UTF-16 code units, a colon, and the
first 32 hex digits of HMAC-SHA256 over it keyed by `.blind/salt`
(`"10:3f9c…"`; each entry must match `^[1-9][0-9]{0,3}:[0-9a-f]{32}$`). `blind apply` fingerprints
every stretch of the corpus text of a listed length that has no letter or digit right before or
after it, and redacts each that matches, in text, scanned cells, names and paths; a cell the
fail-closed fallback would pseudonymise whole is scanned instead, so the value is redacted there
too. An earlier map's entry for a listed value is dropped on the next apply. A cell a column rule
pseudonymises whole by your rule is left to that rule. The entries mean nothing without the salt
(anyone with both could test guesses against them, as with the map's pseudonyms), and a new salt
(`blind init --force`) makes them match nothing, so `init --force` warns when the spec has any; accept
each value again as redact after the next audit. The analyst cannot write the field; `--force` on
`blind plan` loses it with the rest of the saved spec.

## Re-planning with a saved spec

`blind plan <inputs>` reuses `.blind/spec.json` when it exists (`--force` ignores it and plans from
scratch, losing its edits and answers). The saved spec is validated first; an invalid one stops the
plan (exit 2) before anything is profiled or sent.

- **What is sent.** The analyst gets a profile of only what the spec does not cover: columns and
  key paths with no rule, and excerpts not in `seen`. When nothing is new, no model is called.
- **What the analyst may change.** It may add column rules, entities and questions. It may
  classify a saved rule that is its own (`source: "analyst"`), `unknown`, and not the subject of a
  question. Everything else saved is kept exactly as it was, so a rule with `source: "human"` and
  an answered question are written back byte-identical. A reply that would change a saved rule,
  ask again about a column that already has a question, change a saved entity or flip a pattern
  has that part dropped and listed. A new entity's alias or part that is already a form of a saved
  entity is left out of it and listed. A new question whose id is taken gets the next free `qN`.
- **Column rules in `blind.toml`.** After the analyst (or the heuristic), every column and key a
  `[[columns]]` rule matches, or whose header is a `[keep]` term, gets the policy's rule with
  `source: "policy"` and `confidence: 1` ([policy.md](policy.md#columns)). A rule may match a
  header (a JSON key by its last key name), a whole JSON key path (`path`), and be scoped to
  files (`file`) and worksheets (`sheet`). When several rules match one column, the most specific
  wins: scoped (`path`, `sheet` or `file`) over unscoped, then exact over glob, then fewer
  wildcards, then more literal text; only a full tie goes to file order
  ([policy.md](policy.md#precedence)). Every column two rules disagree on is noted with the rules
  and the winner, and a `keep` rule that wins nowhere is warned about. This runs on every
  plan, so a rule added to `blind.toml` applies to columns already in the spec, and a policy rule
  whose `blind.toml` rule is gone goes back to the heuristic rule. A rule with `source: "human"` is
  never overridden (the plan notes it), and an unanswered question about a column the policy now
  decides is removed. Each of these is listed in the notes.
- **Shaped columns follow the patterns.** The heuristic gives `blind` to a column when at least 80% of
  its values are an email, IP address, GUID, host name or MAC address and either that class is in
  `[sensitive].classes` or the shape's free-text pattern is on (`[patterns]` in `blind.toml`, else the
  default: on when its class is listed, IP and host on). Otherwise it is `keep`, so a column cannot
  stay clear while the same values in prose are replaced. A MAC column is classified only when the
  `mac` pattern is on. When the pattern alone made a column blind, the plan notes
  `blind, because policy pattern ip on`. A `[[columns]]` rule still wins.
- **Plates, handles and phones.** Three column shapes have no free-text pattern of their own (or,
  for phones, are better replaced whole), so the heuristic classes them `id` (blinded when `id` is
  listed; a phone column also when the `phone` pattern is on), and the plan notes
  `id blind, shape: plate, 100%`. This holds under `[defaults] columns = "scan"` too: that default
  applies only to columns no rule and no shape decides.
  - **licence plate:** 4–8 capitals and digits with both letters and digits, at most one inner
    space or dash, an optional two-letter region code before it (`7ABC123`, `ST 12-3456`), and up
    to three words before it (`blue Civic 7ABC123`). When every word before the plate is a colour,
    make, model or body style, `blind apply` replaces only the plate and keeps the words
    (`blue Civic` followed by an `Id` pseudonym); any other word before it (a name, say) and the whole cell is replaced.
  - **username / login handle:** one lowercase token of letters, digits, `.`, `_`, `-`, 3–32
    characters with at least three letters (`dana42`, `lee.sample7`, `rspec`), not a dictionary word.
    A handle column also needs digits in its values and mostly distinct values, so a lowercase
    categorical (`cash`/`card`, species names, event names) is not one.
  - **phone:** a value the phone pattern finds ([`patterns`](#patterns)).

  A column is of a shape when at least 80% of its values are; 50% when its header names the shape
  (`plate`, `licence plate`/`license plate`, `vehicle`, `tag`; `login`, `username`, `user name`,
  `handle`, `screen name`, `user id`, `account name`; `phone`, `mobile`, `cell`, `tel`, `fax`;
  whole words, any case, `snake_case` and `camelCase` split, a JSON key path by its last segment).
  A header alone never classifies a column. Not plates or handles: codes whose letter prefix most
  values share (`SKU-10442`, `PRJ-7A3F`, `user1`), a one- or two-letter prefix and a dash
  (`RX-2231`, `B-04`), short codes (`K12`), digits with a unit (`250 MG`), measures, dates and
  numbers without letters (microchips). The mechanical audit runs the same test on every CSV/TSV
  column the spec does not keep, drop or redact, and reports a plate or handle column written in
  clear as a leak.
- **Vocabulary that would shield.** A vocabulary entry the analyst proposes (first plan or re-plan) is
  dropped and listed (`kind: "vocabulary"`) when one of its forms equals a value blinded in a profile
  column (its samples), a map value or canonical form, or a person or org entity form or part. A
  vocabulary form keeps its words in clear, and `blind run --yes` skips the review that would catch it.
  Human vocabulary (`--answer`, `--from-audit`, hand edits) is not checked.
- **The report.** After the spec, `blind plan` prints what was added, classified and dropped.
  `--json` prints that report as JSON instead of the spec:
  `{ "spec", "reused", "added": { "columns", "entities", "questions" }, "classified", "dropped", "notes" }`.

## Feeding the audit back into the spec

`blind plan --from-audit <report.json> -o <out>` turns what an audit could not explain into spec
changes you decide. `<report.json>` is the output of `blind audit <out> --json`, and `-o` names the
same blinded output tree. No model is called.

- **Candidates.** The report masks the values it finds (file and member names are printed as on
  disk), so each finding that points at one value
  (a byte offset, a decoding, a masked value) is mapped back to its place in `<out>` (the file, the
  zip member, its name or content) and the value is read there. It must mask exactly as the report
  says and must not be a pseudonym in the map (`--map`, default `.blind/map.json`); otherwise the
  finding is listed on stderr as not read back and the exit status is 1. A value found inside a
  longer word is taken as that whole word. Each distinct value is one candidate, `c1`, `c2`, ... in
  report order, listed with what raised it, where, and the class it suggests (`id` for identifier
  shapes, `email`, `host`, the class of a spec entity or map value, none for a Title-Case phrase).
- **Not candidates.** Findings that are not one value (a column the spec declares unknown or does
  not mention, an unanswered question, a part the audit could not read, a model chunk not checked)
  are listed and change nothing: `blind plan <inputs>` and `--answer` decide those.
- **Deciding.** On a terminal you are asked about each candidate. Otherwise `--accept c1,c2=org`
  and `--reject c3` (repeatable) decide them; without either, nothing is written. A bad id, an
  accept with no class to give, or a refused reject stops with exit 2 and nothing written.

| Decision | Spec change |
|---|---|
| `--accept c1` | an entity of the suggested class, `{ "canonical": <value>, "aliases": [], "parts": [], "source": "human" }` |
| `--accept c1=<class>` | the same, of `person`, `org`, `host`, `email`, `id` or `location`; refused for a secret or card number |
| `--accept c1=redact` | the value's salted fingerprint is added to [`redact`](#redact): it is written as `REDACTED` and recorded in neither the spec nor the map. What a bare `--accept` does for a candidate the audit raised as `pattern:secret` or `pattern:card`, or whose whole value has that shape |
| `--accept c1=pattern` | the shape pattern the whole value matches (`email`, `ip`, `mac`, `guid`, `phone`, `card`, `address`, `host`, `secret`) is turned on |
| `--reject c1` | a `vocabulary` entity with `source: "human"`, so the mechanical and semantic layers do not raise it again |
| neither | nothing; the next audit raises it again |

- **Values are masked in the output.** `profile`, `plan`, `run` and `apply` print a value from a
  document (samples, candidates, entity names, sheet names, column headers and key paths, question
  text, the values in a `--accept-leaks` listing, and the strings an `apply` refusal quotes: the
  header, key path or sheet a spec rule names, a spec field's rejected value or unknown key, a map
  key, and the worksheet name or token a skipped file's reason quotes)
  as `blind audit` does: the first two characters, `***`, the length (`Qu***12`), so a CI log keeps
  no real names. A saved spec that fails validation is reported the same way by `plan` and `audit`
  as by `apply` (its rejected values and unknown keys masked, the schema's own choices as they
  are), `audit` masks a map key its map refusal quotes, and `profile` and `plan` mask the worksheet
  name or token a "not profiled" reason quotes. They print whole on a terminal, or with
  `--show-values` (on `profile`, `plan`, `run` and `apply`; `audit` has no such option). File
  paths are not values and always print. `profile --json` and `plan --json` are data for tools and
  keep the originals on stdout; their stderr is masked by the same rules.
- **`--accept-leaks`** decides the leaks without asking: every candidate with a `leak` finding (a
  spec entity, a map value or an enabled pattern match that survives, all from the mechanical
  layer) is accepted at its suggested class (`redact` for a secret or a card number, so neither is
  ever stored in the spec or the map), or `id` when it suggests none (a map value a column
  pass pseudonymised as `Value`, an account name in a path). Candidates that are not leaks
  (semantic and model findings, variants in another case) stay undecided unless `--accept` or
  `--reject` decides them, and an `--accept` or `--reject` of a leak wins. A leak that cannot be
  accepted (a saved vocabulary form) is listed with why and left undecided; the rest are still
  accepted. So is a leak that is not sensitive, with the reason printed: a value whose every word
  is a dictionary or field-label word (`Card`, `Phone`; an entity would replace it everywhere, headers
  and file names included), even when an earlier round's map holds it, a
  value that occurs whole in a `keep` column of the output or equals a `[keep].terms` entry, a
  measure (a date, decimal, amount or quantity) and a number of under 5 digits with no letters.
  A value that matches a shape pattern (an email, say) is never left out for its words. Until two classes share a pseudonym, a map value accepted as `id` gets an `Id`
  pseudonym where it recurs, not its column's `Value`.

- **Saved entries are never changed.** New entities are appended; everything saved is written back
  byte-identical. A value that is already a form of a saved entity changes nothing (and is said so);
  accepting a saved vocabulary form is refused (delete it by hand first).
- **Rejecting fails closed.** A value the mechanical layer found as a spec entity, map value or
  pattern match cannot be rejected, nor can a value that contains, as whole words, a form of a spec
  entity or a value or canonical form from the map: as vocabulary it would be kept and would shield
  those words. Accept it or leave it undecided.
- **Then** run `blind apply` and `blind audit` again (`blind run --accept-leaks` does both for
  you). `--json` prints `{ "spec", "candidates", "changes", "undecided", "leaksSkipped", "other",
  "unmapped" }`. The candidates hold the
  values read back from `<out>` in the clear, as the table does, so you can decide on them: treat
  that output as you treat the spec, and do not save it where others can read it.

## Pseudonym styles

`[pseudonyms] style` in `blind.toml` sets the shape of every blinded name (see
[policy.md](policy.md#pseudonyms)). `blind init` writes `readable`; a `blind.toml` without the table is
`compact`; `letters` ([below](#letters-form)) is the third, with no digits. Readable and compact come from
the same HMAC, so one value has the same tag in each. The two rows below are one CSV, blinded under the
readable and compact styles with the same salt:

```text
readable  5580,[Counterparty Label C #8481],[Client Scope Code AR #A888],[Ledger Ref AX #5763],[Owner A #F884],host-ee89.host-470e.example
compact   5580,Org_8481,Value_A888,Id_5763,Person_F884,host-ee89.host-470e.example
```

### Readable form

```text
[<Label> <Letters> #<HEX4>]
```

- **Label**: a class word (`Person`, `Org`, `Host`, `Id`, `Value`, `Place`) or a role label (below).
  ASCII letters, digits, spaces and hyphens only.
- **Letters**: `A` to `Z`, then `AA`, `AB` and so on up to `AZ`, then `BA`. Each label has its own
  sequence, numbered in the engine's sorted request order, so the same input gives the same letters.
  A map that already holds readable pseudonyms pins them; new letters continue after the highest one
  the map holds.
- **Tag**: four uppercase hex digits from the same HMAC as compact. It is unique within one upload and
  is never equal to a real value's token (the check compact makes too).
- A `location` value writes the label `Place` (compact: `Loc_`). An email-class value that is not
  email-shaped writes `Value`. `redact` writes `REDACTED`, in both styles.
- Some shapes are the same in both styles: email addresses, host names (`host-` labels), IPv4 addresses
  in the documentation ranges, GUIDs and numeric IDs (digits for digits, of the same length unless
  that width is full, below). A phone written with separators takes the `Id` form.
- **Numeric IDs widen rather than run out** (AGT-2786). A bare-digit ID gets digits of its own width,
  never equal to a real value in the corpus or to another stand-in. When every value of that width is
  taken (a column of three-digit IDs beside a kept column that holds every number from 100 to 999),
  the stand-in widens to the next width with a free value: `101` becomes a four-digit number such as
  `4813`, still digits only, with a non-zero first digit. An ID written with a leading zero is a
  zero-padded code and widens to one (`007` becomes `0428`, never `4280`). The choice is
  deterministic for the salt and is recorded in the map, so `blind reveal` restores it. A width that
  is crowded but not full still gives a same-width stand-in, and an ID whose width is not full gets
  the stand-in it got before.
- A host or email pseudonym keeps the real top-level domain: every label but the last is replaced,
  and the last is kept when it is alphabetic (`db01.corp.example.de` becomes
  `host-1a2b.host-3c4d.host-5e6f.de`, `ada@example.com` becomes `user_7a8b@host-9c0d.com`). A
  country-code domain (`.de`, `.ch`) or an unusual one (`.museum`) therefore stays readable and can
  narrow down who the documents are about; a last label with a digit or hyphen is replaced too.

### Letters form

```text
<Label> <FIVE>
```

- **Label**: the same label the readable form would take (a class word `Person`, `Org`, `Host`, `Id`,
  `Value`, `Place`, or a role label, below), ASCII letters, spaces and hyphens only; a label with a digit
  falls back to the class word.
- **Five**: five letters from `BCDFGHJKLMNPQRSTVWXZ`, read from the same HMAC as the compact tag (bytes
  240 and up are skipped, so every letter is equally likely). The label is not part of the HMAC, so the
  same value and salt give the same five letters under any label. They are unique within one upload and
  never equal a real value's token; a collision takes the next candidate (the HMAC with a counter
  appended), as the other styles do. Example: `Staff KQZTB`, `Org MRDHX`.
- Shape: `^[A-Za-z][A-Za-z -]* [BCDFGHJKLMNPQRSTVWXZ]{5}$`. No person, org, location, id or value stand-in
  holds a digit. The shaped stand-ins listed above (emails, host names, IPv4, GUIDs, numeric IDs) keep
  their shape, digits included.
- The name-safe twin turns the label's spaces into `_`: `Front Desk KQZTB` becomes `Front_Desk_KQZTB`.
- A map that already holds letters stand-ins pins them, and their five letters are not issued again.

### Role labels

For a value in a CSV or TSV column, an XLSX column or a JSON key, the label is the header or key as
written in the input:

- Words are split at `_`, `-`, spaces and camelCase and set in Title Case: `client_scope_code` reads
  `Client Scope Code`, and `Ledger Ref` stays `Ledger Ref`.
- At most 24 characters. Whole words are kept while they fit; a single word longer than 24 is cut to 24.
- **Fallbacks** to the class word: a generic header (`name`, `value`, `id`, `field`, `column` or `col`,
  in any case); an empty header or one with no letters; a header with non-ASCII characters; a header
  that is itself a pseudonym or holds a `Word_HHHH` token; a header cell the engine changed, so that its
  output is not the header as written.
- Free text, text files, Word documents and transcripts have no column, so they take the class word.
- **Which label a value gets.** A pseudonym is derived once per entity, and its label is the one of the
  first *labelled* request for that entity in sorted order, whichever spelling sorts first. A value met
  only without a label (free text, say) takes the class word. A value that is already issued under
  one label keeps it in every column and file. In kit 2 the note's `Quillfeather` sorts before the
  `Counterparty Label` column's `Quillfeather Holdings`; the organisation still reads
  `[Counterparty Label C #8481]` in the full output (it used to read `[Org C #8481]`), and the CSV on
  its own gives the same line:

```text
5580,[Counterparty Label C #8481],[Client Scope Code AR #A888],[Ledger Ref AX #5763],[Owner A #F884],host-ee89.host-470e.example
```

### Name-safe form

A slot that cannot hold brackets, spaces or `#` takes the name-safe twin of the readable form: the
label's spaces become `_`, and the brackets and `#` go. `[Org A #5CF4]` has the twin `Org_A_5CF4`. A
letters stand-in has one too: `Org MRDHX` is written `Org_MRDHX`.
Compact pseudonyms already fit these slots, so compact output does not change. The twin is used in:

- sheet names and defined names: the defined name `Brambleworth_Total` is written `Org_A_5CF4_Total`;
- file and folder names: `reviews/Brambleworth Freight.txt` is written `reviews/Org_A_5CF4.txt`. A
  pseudonym that would touch a letter or digit of the name is set off with `_`, as above;
- Office linking IDs, and account names in paths held in Office metadata;
- URLs: a pseudonym inside a URL token is written as its twin, so `…/Brambleworth%20Freight/q1.pdf`
  is written `…/Org_A_5CF4%20Freight/q1.pdf`.

`blind reveal` restores both forms (see [How `blind reveal` reverses a blinded file](#how-blind-reveal-reverses-a-blinded-file)).

### Input refusal

Under `readable`, `blind apply` refuses input that already contains a readable pseudonym or its
name-safe twin: in a file name, a sheet name or cell, a defined name, a Word paragraph or a text line.
It writes nothing and exits 2. The message names the file and line (or the sheet and cell) and never
the text itself:

```text
blind apply: notes.txt:1: this line already holds readable-pseudonym-shaped text; refusing under the readable style (nothing written; the compact style does not refuse)
nothing was written
```

The refusal keeps reveal from rewriting author text: a value that already looks like a pseudonym would
be restored as if blind had written it. `compact` does not refuse.

## How `blind apply` uses the spec

`blind apply <inputs> -o <out>` reads `.blind/spec.json` and `.blind/salt` and refuses (exit 2,
nothing written) if either is missing or the spec is invalid, or if a file or folder it would write
inside `<out>` is already a symbolic link (it never writes through one). Spec `file` values are paths relative
to an input directory, or the file name for a file named directly. This release handles CSV/TSV,
JSON and JSONL (`.json`, `.jsonl`, `.ndjson`), XLSX workbooks (`.xlsx`), text (`.txt`, `.md`,
`.log`), DOCX (`.docx`) and WebVTT and SRT transcripts (`.vtt`, `.srt`); any other file is listed
and not written (exit 1). Transcripts are found by content, not by name (see
[transcripts](#transcripts-in-apply) below).

**Table columns.** The header row is found the same way `blind profile` finds it, so spec headers always match: the earliest of the first 20 rows that fills more than half the table's width and is mostly non-numeric text, or row 1 if no row qualifies.

| Rule | Result |
|---|---|
| `treatment: keep` (any class) | Byte-identical, except that a value blinded elsewhere is replaced (see recurring values below), never a digits-only one in a cell that reads as a number, amount or date (see numbers stay whole below). Cells that contain a spec entity or pattern match are left alone and reported as a warning that names `scan` as the fix. |
| `treatment: scan` (any class) | Kept as written except for what the free-text scanner finds, exactly as in a text file: pattern matches, spec entities, recurring values, people named only in prose and the value after a context keyword. CSV/TSV cells, JSON string values and XLSX text cells alike. Reported as `scanned`. |
| `treatment: blind`, class `person`/`org`/`host`/`email`/`id`/`location` | Every non-empty cell gets that class's pseudonym. |
| `treatment: blind` with `unknown`/`vocabulary`, or `value` with any other class | Every non-empty cell gets a `Value` pseudonym. |
| `treatment: drop` (any class) | CSV/TSV: the column is removed from the header row down (rows above the header, such as a title, are left whole). JSON/JSONL: each member with that key path is removed with its key and one separating comma, so the document stays valid with its layout; a path of record-ID keys (`.*~`) or the root (`$`) cannot be dropped (an error). XLSX: see the workbook rules below. Reported as `dropped`. Its values still recur: see recurring values below. |
| `treatment: redact` (any class) | Every non-empty value becomes `REDACTED` (a JSON number becomes the string `"REDACTED"`). Reported as `redacted`. Its values still recur: see recurring values below. |
| `class: unknown, treatment: value`, or **no rule at all** | Fail closed. First, a column whose header (or a JSON key's last key) names a birth date (`dob`, `d.o.b`, `date of birth`, `birth date`, `birthdate`, `birthday`, `born`, `bday`, in any case, separator or camelCase) is **redacted**, never exempted as a date measure and never pseudonymised into the map: every non-empty cell is written as `REDACTED`, reported as `unknown → redacted (birth-date header, no rule)`, and `blind plan` notes `redact, birth-date header, no rule`. An XLSX number or date cell in it cannot hold text in place and is written as serial `0` (no date); a workbook with a pivot or chart cache is refused, as for any redacted column. A visit or invoice date column is unaffected. Any rule that decides the column (a `keep` on `pet.dob`, a `blind` rule, `drop`, `redact`, `scan`) wins, and `[defaults] columns = "scan"` does not exempt it. The audit counts a CSV/TSV cell in such a column that is not `REDACTED` as a leak. Otherwise, if distinct ratio ≥ 0.5 and (digit ratio ≥ 0.3, or dictionary-word ratio ≤ 0.3, or ≥ 80% of values are Title-Case multi-word), every cell gets a `Value` pseudonym, reported as `unknown → pseudonymised`; a column whose values are mostly people's names (at least half are two to four Title-Case words, or `Surname, Given`, with a common given name first or a common surname last, and no place, organisation, breed or role word) gets `Person` pseudonyms instead, reported as `unknown → pseudonymised as people`, so their name parts recur (below). Two kinds of column are exempt: **measures**, where ≥ 80% of values are a date, a time, a decimal or grouped number (`38.6`, `1,250`; with a decimal comma, `136,1`, `4,25`, `1.250,75`, and in a `;`-delimited file also `4,250`), a currency amount (`$120.50`, `40.00 EUR`) or a quantity with a unit (`38.6 lb`, `12%`, `5 mg`), and plain integers are not measures, except that a column where ≥ 80% of values are 10- or 13-digit Unix times in 2000-01-01..2100-01-01 (`1700000000`) counts as dates, and an XLSX numeric cell whose number format is a date or time (a serial such as `46000`) is a date and is never renumbered unless a rule says so; and **small categoricals**, at most 10 distinct values over at least 4, ≥ 75% of values repeating, no codes (digit ratio < 0.3, every value has a letter) and not Title-Case names (`Canine`, `Feline`; `M`, `F`). Otherwise the column is kept (`unknown → kept (low cardinality)`, or `kept (not identifier-like)` for prose, measures and categoricals), but spec entities and patterns are still replaced inside its cells. A rule always wins: give a column a class or `blind` to pseudonymise it anyway. A cell whose whole value is also a whole cell of a `keep` or `scan` column anywhere in the corpus is not pseudonymised: it is scanned as text, and the report counts it. With `[defaults] columns = "scan"` in `blind.toml` ([policy.md](policy.md#defaults)) none of this runs: every such column is scanned, reported as `unknown → scanned`. |

**Keep-term cells.** In a column pseudonymised whole (a `blind` or `value` rule, the fail-closed
test, or a detector that classified it), a cell whose whole value is a `blind.toml` keep term, ignoring case and runs of spaces, is
treated as a `keep` cell and written as it was; it is not recorded in `map.json` and the report
counts it per column. Only an exact whole-cell match counts, and in a workbook only a text cell (a
number cell is renumbered as before). A non-`vocabulary` spec entity (its name, an alias or a part),
the redact list and a dropped or redacted value all win over the term ([policy.md](policy.md#keep)).

A rule that names a column the file does not have is an error, so a stale spec never quietly stops
blinding a column. Rows above the header and the header row itself are treated as free text, with
one exception: a detected header row is never changed by a lone name part (see **Header cells and
JSON keys** below).

**One entity, one pseudonym.** A value gets one pseudonym across classes: a name blinded as a
transcript speaker (`person`) and pseudonymised again in a `value` column keeps the speaker's
`Person` pseudonym rather than getting a `Value` one too. A value is matched under the other
class's canonical form (`Quill, Avery` finds the person `Avery Quill`), and an earlier map counts.
The specific classes are issued before `value`, so their shape is the one kept. A `person` and a
`value` join only when the text is written like a full name (two or more words with letters and no
digits): a pet called `Rex` in a `value` column and an owner or speaker called `Rex` are two
entities with two pseudonyms. Other classes (a phone as `id` and as `value`) always join. Phone-shaped values
canonicalise to their digits in every class, so `(801) 555-0100`, `801-555-0100` and
`+1 801 555 0100` share one pseudonym (`blind reveal` restores each as the form the map records). A
value of bare digits is never read as a phone by canonicalisation, so numeric IDs keep their length (the pattern reads a bare run as a phone only from its context, see `phone`), unless their width is full ([numeric IDs widen](#pseudonym-styles)).

**Recurring values.** Once every column is decided, each value a column rule pseudonymised, each XLSX
or DOCX identity metadata value replaced whole (creator, last modified by, comment and revision
authors, Manager, Company, the person who last refreshed a pivot cache (`refreshedBy`), user IDs
and account names in paths, with their class), and each
value an earlier map holds, is replaced with the same pseudonym wherever else it appears: in text
files, header and preamble rows, cells kept as text or under `keep`, JSON strings and keys, and DOCX free text (matched across runs
like any other DOCX match). The
value as written matches, and so does its canonical form when that differs by more than case ("Example
Widgets" for "Example Widgets, Inc."). Matching is by whole token, with the entity case rules: a short
all-capitals code only exactly, a single capitalised word only where the text is capitalised too,
anything else in any case. The longest form wins at each position, and a spec entity wins a tie. Left
out, so ordinary prose is not rewritten: values with fewer than 3 letters and digits (`42`, `N/A`),
values made only of dictionary or field-label words (`open`, `Main Office`, `Card`), spec vocabulary forms, values from
columns classed `vocabulary`, the email local parts of a blinded email, and the host labels of a
blinded host that hold no digit (`registry`, `example`). `blind audit` still reports any of these
that survive, and spellings the case rules leave, so add them to the spec as entities if they must go.

**Numbers stay whole.** A recurring value written only in digits (`1048`, `2026`), from a blinded
or removed column or an earlier map, is never matched inside a longer number: not right after a
digit and a `.` or `,` (`3.1048`, `1,048`), nor right before a `.` or `,` and a digit (`1048.93`,
`1048,50`). Sentence punctuation still ends it, so `check 1048.` and `1048, then` are replaced. And a
cell under `keep` (or a JSON value under a `keep` path) whose whole value reads as a number, a
currency amount (sign, currency symbol, accounting parentheses, thousands separators, decimals,
percent) or a date, date-time or time never takes a digits-only value at all, so a kept `1048`,
`-1048.93`, `$1,048.00`, `(1048.93)` or `2026-01-05` comes through as written. Names, emails and
values with letters (`A1048`) still recur into kept cells, and a digits-only value still recurs into a
kept cell of free text (`see invoice 1048`). `blind audit` reports a blinded digits-only value left
inside a longer number as a candidate (`inside a longer number`), and one left in a kept CSV/TSV cell
as a candidate kept by rule.

**Bare host labels.** A host label with a digit in it is a known original once its host is blinded:
the `123456789012` of `123456789012.registry.example`, or `web01` of `web01.corp.example`. Written
alone elsewhere (the account number on its own in a sentence, in any file of the run), it gets the
label's pseudonym, the same `host-` label the host's pseudonym uses (`host-1a2b`), whether the bare
token comes before or after the host. The labels come from hosts a column rule pseudonymised, hosts
the `host` pattern finds in free text, and an earlier map's host labels. The usual exclusions still
apply, so these do not recur bare: a label of fewer than 3 letters and digits (`s3`, `a1`), a label
of one to three digits only (`443`), a dictionary or field-label word, and a spec vocabulary form.
`blind audit` reports a surviving one as a candidate (a host label of a blinded value). Output
written before 0.4.0-rc.1 can still hold such a label: apply again from the originals to replace it.

**Values of `drop` and `redact` columns** (and a `blind` column of class `secret`, which redacts) recur too, but as `REDACTED`, never as a pseudonym: they are not recorded in `map.json` (nor any name part or canonical form of them), so `blind reveal` has nothing to restore. If some other column pseudonymises the same value, that pseudonym wins. A fail-closed (unruled) cell that holds one inside a longer text is scanned as text, not pseudonymised whole, so the map never holds the text. An earlier `map.json` that holds such entries loses them on the next `blind apply`, which warns with the count (never the values).

**Name parts.** Each person a column rule pseudonymised (or Office metadata names, or an earlier map holds) also has each part
of their name replaced on its own, with that person's pseudonym: `Quill approved it; Avery agreed`
after `Avery Quill` was blinded in an Owner column. A part is each word of the name as written and of
its canonical form, and each piece of a hyphenated word, matched like a single capitalised word (so
`quill` in lowercase is left alone). Only a value shaped like a name has parts: no digit, and one
to four words of letters per segment (`Quill, Avery` and `Avery & Bea Quill` qualify), with no
organisation word (`Rescue`, `Clinic`, `LLC`, ...). A date, a licence number, an email or an
organisation in a person column (`17-Sep-1983`, `Hill Valley Rescue`) recurs only whole, so `Sep` in
`1-Sep-2024` or `Valley` in a kept `Example Valley Clinic` is never touched. Left out, as the audit
leaves them out: parts with fewer than 3 letters, dictionary words (`Will`, `Price`), field-label
words (`Card`, `Phone`, `Email`, `Address`, `Agency`, `Fax`, ...), honorific and role words (`Dr`,
`Mrs`, `Front`, `Desk`, `Nurse`, `Vet`, ...), keep-list terms and vocabulary forms. A column
person's part that is also a word of a value in a `keep` column written as a proper name (at most
six capitalised words, such as `Example Valley Clinic`) is left out too; kept prose (`spoke to
Quill again`) shields nothing. The whole name still recurs in every case, and the apply report
says `N name parts not recurred (common words)`. A month or weekday part (`Jan` of `Jan
Vellacourt`) is matched alone except in a date: next to a day number or year (`9 Jan.`, `Jan 2026`)
or joined to one by `-`, `/` or `.` (`1-Jan-2026`, `Jan-2026`, `01/Jan/26`). A part two
different people share (`Quill` for `Avery Quill` and `Bea Quill`, or a column person and a
transcript speaker) gets its own pseudonym, never either person's, and the apply report lists those
pseudonyms. A cell of several people where a name shares a surname (`Dana & Lee Quillfeather`,
`Dana and Lee Quillfeather`, `Dana + Lee Quillfeather`, `Quillfeather, Dana & Lee`) still gets one
pseudonym as a cell (a cell of full names, `Dana Quillfeather & Lee Marwick`, gets one per person:
[cells of several people](#cells-of-several-people)), but each person in it has parts of their own, the shared surname
included: a bare given name takes the surname of the next full name (else the reversed `Surname,`
before it), so `Rex Quillfeather` in a pet column or `the Quillfeather household` in prose is
replaced. A surname two of them share is a part two people share (own pseudonym, above), each
person recurs as a full name (`Dana Quillfeather`, `Lee Quillfeather`) with the pseudonym that name
has wherever else it is written, and the cell is read as those people when an initial or a titled
surname is resolved to one. A cell with no surname to share (`Dana & Lee`) is read as one name, as
before. Spec entities are not split this way: their parts are the ones the spec lists. A cell
pseudonymised as `value` that reads as a person's name (`Avery Quill`, `Quill, Avery`; the same test
as a column of people) has name parts too, which carry that cell's `Value` pseudonym.

### Cells of several people

A cell of a person column that holds two or more full names separated by `;`, a line break, `&`,
`+` or the word `and` (`Nora Teasdale; Owen Brandvik`) is written one stand-in per person, with the
separators and spacing exactly as written: `[Workers C #CA35]; [Workers E #881E]`. Each person's
stand-in is the one that person gets written alone in any other file or column, so the cell joins
to payroll, a schedule or a staff list. Reveal restores the cell byte for byte. A cell is split this
way only when every name in it is a full name of its own (two to four words, no digit, no
organisation word); a cell where a name borrows a surname (`Dana & Lee Quillfeather`) or is written
`Surname, Given` keeps one stand-in for the whole cell, as above, so reveal still restores it
exactly. blind never splits on `,` (`Owen Bellamy, PT` is one person with a credential) or `/`
(`Main / Room 1`). The apply report counts the cells split this way (`people` in the JSON report),
and warns about cells with a full name on each side of a comma (`commaNames`): each of those is one
person written `Surname, Given`.

### First and last name columns

A given-name column and a surname column in one CSV or TSV table (`first_name` and `last_name`,
`First Name` and `Last Name`, `Given` and `Surname`, `emp_fname` and `emp_lname`) are one person per
row. `blind plan` proposes the pair: the given-name rule gets `joinWith` naming the surname column,
and both rules class `person`, treatment `blind` (with a note saying so). Approve it like any rule,
or remove `joinWith` (or mark the rules `source: "human"`) to blind each column on its own. You can
also write the rule yourself, or have `blind.toml` write it (`join_with`,
[policy.md](policy.md#columns)). The pair is proposed only when people are sensitive, only when
the two headers differ just by the half they name, and never over a human rule.

With `joinWith`, the headers and columns stay as they are. Each row's person is `given surname`
(each cell trimmed, one space), the same person as that full name written anywhere else, with the
same stand-in. The stand-in is split at its last space: the given-name cell gets everything before
it and the surname cell everything after it, so `given cell + " " + surname cell` is exactly the
person's stand-in in another file.

| Style | Full-name stand-in elsewhere | Given-name cell | Surname cell |
|---|---|---|---|
| letters | `Workers DRTCK` | `Workers` | `DRTCK` |
| readable | `[Workers C #CA35]` | `[Workers C` | `#CA35]` |
| compact | `Person_CA35` | `Person` | `CA35` |

A compact stand-in has no space, so it is split at its last `_` instead: there the two cells join
with `_`. A cell's own leading and trailing spaces are kept. A row with only one of the two cells
filled blinds that cell whole as a person. The map records each person's given name and surname as
written (`person-given` and `person-family` entries, which reuse the person's stand-in), and
`blind reveal` restores each cell of the pair, its spacing kept. As for every value, one written form
is kept per person: a person whose given name is written `Nora` in one row and `NORA` in another
comes back as the one form the map records (the code-unit smallest), in both rows. A
`join_with` in `blind.toml` that matches no other header of the table, or several, pairs nothing:
`blind plan` notes it and the column is blinded on its own. The pair is a CSV and TSV feature: a
`joinWith` on a worksheet column is refused (export the sheet as CSV), and a JSON key cannot use it.

**Header cells and JSON keys.** A header cell names its column, and rules, consumers and the next
run's spec refer to the column by that name, so a lone name part never changes one: `Tips` stays
`Tips` in `pay.csv` when `Ada Tips` is blinded in `staff.csv`, and so does a part two people share
(pseudonymised as itself, above), or a part of a name in a `drop` or `redact` column (written as
`REDACTED` elsewhere), in the same file or any other file of the run, and when it comes back as an
earlier map's entry. This covers every cell of a detected header row in a CSV or TSV file
and in each XLSX worksheet (and the table column and pivot field names that repeat one), and JSON
and JSONL structural keys (field names). A whole recurring value still replaces a header cell that is
it or holds it (a pivoted sheet whose headers are client names, `Acme Roofing Q1`, or a header that is
someone's full name), and spec entities and patterns are replaced there as in any free text. The
apply report lists each header cell (or JSON key) the output changed, by column and original text
(`header cells changed` per file; `headerCellsReplaced` in the JSON report: `index`, `sheet` for a
workbook, and `header`), since a rule naming that column needs the new name. It also warns about each
header cell (or key) it kept that holds a word of a blinded person's name (`headerPartsKept`, same
shape): a column name such as `Tips` is the point, but a roster pivoted by first name or surname
(`Week,Avery,Bea`) keeps those names too, so check the list and add a spec entity for any that is a
person (a spec entity is replaced in a header). Rows above the header
(a title, a note) are free text as before, name parts included. When no row looked like a header and
row 1 stands in for one, that row may be data, so it is free text as before too. An XLSX shared string
a header cell shares with another cell is written once for both, as free text. DOCX tables have no
header row: their cells are free text. `blind audit` reports a name part surviving in one of these
places as a `candidate` (`kept as a column header ... check it is not the person's name`), not a
leak, so the audit's status is `candidates`, not `clean`.

**Key/value blocks.** A vertical record (`Client | Dana Example`, then `Phone | ...`, `Card | ...`,
`Email | ...` below) puts labels in one column and values in the next. When a rule pseudonymises a
CSV or XLSX column that has a column to its right and whose cells are short labels (at least two
filled, each at most three words, and at least 60% of them made only of dictionary, field-label,
honorific or role words), the label cells stay as written and are scanned as text: they are never
values of the rule's class, so `Card` never becomes a person. A cell in that column that is not a
label is still pseudonymised. The value beside the column's own header (`Dana Example` beside
`Client`) is what the rule meant: it gets the rule's pseudonym, and recurs like any column value.

**One person, one span.** Parts of the same person next to each other, in any order, are replaced
once, as one span, when only a joiner separates them: spaces, a comma, `+`, `.`, `_`, `-`, or a
URL-encoded space or comma (`%20`, `%2C`). So `q=Avery+Quill`, `Quill, Avery - schedule`,
`Quill.Avery` and `Avery%20Quill` each become `Avery Quill`'s pseudonym once
(a pseudonym after `q=`, or one before ` - schedule`), and a match may start right after a URL escape. A
dotted initial right before or after such a span that is the initial of another word of that
person's name is taken in too (`Quill A.` is one span). Two different people (`Avery, Bea`), a
repeated word (`Quill Quill`) and a sentence break (`Avery. Quill`) are not joined.

**A given name before a known surname.** A surname that recurs alone (`Quillfeather`, from the
column person `Dana Quillfeather`) with a capitalised word right before it, on the same line and
separated by spaces only, is a different person's full name: `Sam Quillfeather (sister)` is
replaced whole, as a new person with a pseudonym of its own, never `Dana Quillfeather`'s, so the
given name does not survive. A name particle between them stays inside the span (`Ann O' Quillfeather`;
particles: `O'`, `Ó`, `Ní`, `Mac`, `Mc`, `de`, `del`, `van`, `von`, `bin`, `al-`). The word must not be
a dictionary word, honorific or role word, month or weekday, keep term or vocabulary form, and must
not already be part of another match. The apply report counts these per file (`names replaced whole
as a different person`; `joinedNames` in the JSON report).

**Titles and initials.** A person's canonical form leaves out leading honorifics and role words
(`Dr`, `Mrs`, `Nurse`, ...) when two or more words are left, and the dot of an initial: `Dr. Avery
Quill`, `Avery Quill` and `Quill, Avery` are one person, as are `Dr. A. Quill` and `A Quill`. Two
shorter forms are resolved to a known person only when the corpus leaves no doubt:

- an initial and a surname (`A. Quill`) is the one known person with a full name of that surname
  and initial (`Avery Quill`), provided no other known person with that surname has a different
  initial. Next to `Avery Quill` and `Rex Quill`, `A. Quill` stays a person of its own;
- a title and one name (`Dr. Quill`, as written in a column, a speaker tag or prose) is the one
  known person with that name, or, when several have it, the one ever written with a title (`Dr. A.
  Quill`, when the owner `Rex Quill` never is). In prose the title stays as written (`Dr.` followed by the person's pseudonym).

Known people are those from columns, speakers, the map and names found in prose (below). Anything
ambiguous is left as before: the lone name is a shared part with a pseudonym of its own.

**People named only in prose.** A person no column, transcript speaker, earlier map or spec entity
names is found in the free text itself (text files, DOCX paragraphs, and the cells, headers and JSON
strings scanned as free text; never a cell under `keep`), with no model, and blinded like a column
person: the whole name everywhere, and its parts on their own under the name-part rules above. A
Title-Case run counts as a person only with positive evidence, because a wrong guess rewrites
ordinary prose:

- an honorific before it: `Dr. Okonkwo`, `Mrs Lindqvist`, `Mr. Theo Brannagh` (the one to three
  name words after the title are the name; `Dr.` itself stays), or
- a common given name from a built-in list followed by one or two more name words: `Avery Quill`,
  `Marisol J. Okonkwo`. The last word must be a common surname or a word of 3+ letters that is not a
  dictionary word. A given name that is also a dictionary word (`Will`) needs a listed surname after
  it, and is not taken at the start of a sentence (`Will Brown be there?`).

A lone given name is never enough (`Bella` or `Max` alone is as likely a pet). A name word is not an
honorific or role word, a function word, a month or weekday, a drug name ending (`Rimadyl`,
`Carprofen`), or a place, street, organisation, species, breed, record-heading or US state word; a
run that carries on into one of those (`Jordan River`, `Logan Animal Clinic`, `Jack Russell
Terrier`) is not a person, nor is `Jack Russell`. Left as written too: keep-list terms and
vocabulary forms (whole or any word of them), and a name wholly inside a value of a `keep` column
(`Dr. Okonkwo` when a kept Vet column says `Dr. Marisol Okonkwo`), so keeping a column keeps its
names in prose. The apply report counts these replacements per file (`names of people found only in
prose replaced`; `proseNames` in the JSON report). To keep a name it finds, add it to `[keep]
terms` or as a `vocabulary` entity.

**JSON and JSONL.** Rules name a key path with `jsonPath` (see [key paths](#key-paths)); a `header`
or `sheet` rule on a JSON file is an error, as is a rule for a key path the file does not have. The
table above applies to each key path's values as it does to a column's cells:

- Strings and numbers are values. A number counts as written, so the string `"9123"` and the number
  `9123` under one key path get the same pseudonym (a numeric ID stays numeric). A number whose
  pseudonym is not a number (a `Person` or a `Value` pseudonym, in either style) is written as a JSON string. `true`,
  `false` and `null` are never changed.
- Keys that are record identifiers are the values of their `.*~` key path and are rewritten like any
  other value, so an ID used as a key and the same ID used as a value get the same pseudonym. If
  blinding would give two keys of one object the same name, apply refuses (exit 2, nothing written).
- Other keys (field names) are free text, like a table's header row, and like it are never changed
  by a lone name part (see **Header cells and JSON keys** above).

Edits are spliced into the original text: indentation, spacing, separators, key order, the escaping
of untouched characters and the trailing newline are unchanged, and JSONL stays one record per line.
A file that does not parse (strict RFC 8259; for JSONL, each non-blank line) is listed and not
written (exit 1).

**Free text** (text files, and the non-blinded cells above). Enabled `patterns` are matched first,
and each match is replaced whole. Then every entity `canonical`, alias and part is replaced, longest
form first and whole words only. All forms of one entity share one pseudonym. Case rules depend on
how the form is written:

- An acronym (no lowercase letters, at most 6 letters, such as `EXW`) matches exactly.
- A single capitalised word (such as `Avery` or `May`) matches only where the text is capitalised,
  so `may` is left alone.
- Anything else matches case-insensitively, with any run of whitespace between words.

**Context keywords.** Free text is also searched for secrets said after a keyword (`gate code
4471`, `pw: hunter2`, `acct ending 0042`, `DOB: 04/12/1980` or `DOB June third forty-two`, `plate ST 7AB C12`,
`username dana42`, `badge 7316`, `spare key under the green mat`): the value becomes `REDACTED` and the
keyword stays; the value may follow a few ordinary words (`combo changed to 47-11-09`) or sit in the
next table cell (`| Owner DOB | 01/02/1960 |`). It is not a pattern and not in the spec; `[context]` in `blind.toml` switches it and
adds keywords ([policy.md](policy.md#context)). A redaction is written the same way a `redact`
column is, and is not recorded in the map.

**Spoken values.** Values read aloud match no written shape, so free text is also searched for
them, alongside the patterns:

- A run of four or more digits spelled out one by one (`zero`/`oh` to `nine`, `double five` and
  `triple oh` counted as two and three digits, any case), joined by spaces, a comma, a full stop, a
  dash or one line break: `eight oh one, five five five, zero one four two` is the number
  `8015550142`. It is classed by the first enabled pattern that matches the digits whole and is an
  `id` otherwise, so it gets a numeric pseudonym of the same length (wider only when that width is full). Fewer than four digits, or
  number words with other words between them (`two dogs, one cat`), are left alone. This detector
  has no switch; note that a counted-out sequence such as `five six seven eight` is also replaced.
- An email address spoken word by word: a local part whose words are joined by `dot`,
  `underscore` or `dash`, then `at`, then a domain whose labels are joined by `dot` and whose last
  label is a known top-level domain (`avery dot quill at example dot com`). A written `.` works in
  either half (`jane.doe at example.com`). A one-word local part that is ordinary prose before
  "at" (`look`, `me`, `us`, `this`, ...) is not an address. On only when the `email` pattern is.

Each spoken value is replaced whole, and its pseudonym is the one the written form gets
(`avery.quill@example.com`, `8015550142`), so a value spoken in a transcript and written in a table
share one pseudonym. Spoken values and pattern matches are taken leftmost first, the longest at the
same start, so `jane at example.com` is one address, not a name and a host. The map records the written form,
so `blind reveal` puts back `8015550142`, not the spoken words.

`vocabulary` entities are kept as written and shield their words from other entity forms. A vocabulary form wins any length tie with another form, so a vocabulary acronym such as `SAM` is kept even when a person part `Sam` (which matches any capitalised text, including all-caps) has the same length.

**Kept hosts.** A host name equal to, or under, a domain-shaped term of the `blind.toml` keep list
(`terms = ["vendor.example.net"]`; a leading `*.` is ignored) is kept as written: `api.vendor.example.net`
stays, `badvendor.example.net` does not. Terms without a dot never keep a host, and the keep list
does not keep email addresses. Each file's report counts the hosts kept this way. Without a
`blind.toml` no host is kept; an invalid one is refused (exit 2).

**DOCX.** Column rules do not apply (a rule naming a DOCX file is an error). Every part is
rewritten at the XML level, so everything not blinded is copied byte for byte, except the document
dates and zip metadata below ([Document dates and zip metadata](#document-dates-and-zip-metadata)):

- Text is free text, matched per paragraph across runs: Word splits `Acme Corp` into runs such as
  `Ac` + `me Corp`, and the match is still found. Its pseudonym goes into the run where the match
  starts and the rest of the match is removed from the later runs, so the number of runs, their
  formatting and the paragraphs are unchanged. A tab, break, field character or other object
  between runs separates words.
- This covers the body, tables, headers, footers, footnotes, endnotes, comments, text boxes, chart
  labels and field instructions (`w:instrText`, matched apart from the visible text).
- Tracked changes: a paragraph with insertions or deletions is matched both as accepted and as
  rejected, and every match from either reading is replaced, including in deleted text
  (`w:delText`).
- Authors and initials on comments and revisions (`w:author`, `w:initials`), people and presence
  IDs, `dc:creator`, `cp:lastModifiedBy`, Manager and Company are replaced as a whole with a
  `Person`, `Id` or `Org` pseudonym even when the spec does not list them. Other document
  properties (core, app, custom), drawing names and alt text, form-field and content-control text,
  document variables, mail-merge strings and external hyperlink targets are free text.
- Office's own linking IDs are rewritten wherever they are (see **Office structural IDs** below).
- A spec value or pattern match (any shape, as for a workbook) in a part or attribute nothing here
  rewrites, such as custom XML, stops the document (listed and not written, exit 1), naming the part
  and element but never the value.
- **Custom XML data parts.** A part in no known OOXML namespace (`customXml/item1.xml`: a CRM or
  line-of-business schema) is not rewritten at all, so it stops the document when it has any
  non-empty attribute value or character data that is not structure: `custom XML part
  customXml/item1.xml holds data blind cannot confirm it blinded; remove the part or save without it`.
  The empty parts Word and Excel write themselves are allowed: a bibliography `b:Sources` with no
  `b:Source` (only its style attributes), cover-page properties with empty values, and SharePoint
  content-type and metadata stubs (`xsi:nil`, empty values, the type's own name and id). The same
  rule applies to a workbook's `customXml/item*.xml`. The audit reports any other such part of a
  written package as a `leak` of class `custom-xml`, naming the part.
- Images are replaced with 1x1 placeholders unless `[images] keep = true`, which copies them
  unchanged and warns (see [`[images]`](policy.md#images)). Embedded fonts (`.odttf`, `.ttf`, `.otf`,
  `.fntdata`) are copied unread and listed in the file's report. A package that cannot be read, has a part
  this handler does not know that holds text, or embeds another file (an OLE object, a chart's
  workbook, macros) is listed and not written (exit 1). So is one with a saved thumbnail
  (`docProps/thumbnail.*`), a picture of the original first page.

<a id="transcripts-in-apply"></a>**Transcripts.** A file is a transcript by its content:

- **WebVTT**: a `WEBVTT` first line and at least one cue timing line (`00:00:01.000 --> 00:00:04.000`).
- **SRT**: a numbered cue with a timing line first, and at least 80% of the blank-line-separated
  blocks are such cues.
- **Text and DOCX**: at least 80% of the non-empty paragraphs (and at least two) are timestamp,
  speaker, text entries: `[00:00:03] Avery Quill: text`, `00:03 Avery Quill` with the text on the
  next line or in the next paragraph, `00:00:03.120 --> 00:00:05.480` then the speaker then the text,
  or `Avery Quill   0:03` (the speaker first, as a Teams transcript saved as Word has it). For a
  text file, a paragraph is a run of non-blank lines, also split before every line that starts with
  a timestamp; for a DOCX, it is a body paragraph (as accepted, when it has tracked changes).

A `.vtt` or `.srt` file that is none of these is listed and not written (exit 1). A text file or
DOCX that is not transcript-shaped is blinded as ordinary text or DOCX. In a transcript:

- Every speaker tag or prefix is replaced with that speaker's `Person` pseudonym, even when the spec
  does not list the speaker: VTT voice tags (`<v Avery Quill>`), caption prefixes (`Avery Quill:`,
  `- Avery:`, `>> Avery:`) and the speaker of a timestamped paragraph. A caption prefix made only of
  dictionary words (`Note:`) is not read as a speaker. A tag equal to a keep-list term or a spec
  `vocabulary` form, or made only of honorific and role words (`Front Desk`), is kept and counted in the
  report.
- One speaker, one pseudonym: the speaker's name, each capitalised part of it (given name, surname),
  and every capitalised spoken word within one edit of a part of four or more letters (`Avary` for
  `Avery`) are matched like recurring values, in every file of the corpus (a speaker named in a CSV
  cell or another document gets the same pseudonym there). A part or misspelling that fits two
  people (two speakers, or a speaker and a person blinded in a column) gets its own pseudonym. Parts
  and misspellings the name-part rules leave out (fewer than 3 letters, dictionary words such as
  `May`, honorific and role words such as `Dr`, keep-list terms, vocabulary forms) are not matched; the tag is still replaced.
- GUIDs in VTT cue identifiers (Teams writes `<guid>/12-0`) are replaced with GUID-shaped
  pseudonyms even when the spec's `guid` pattern is off.
- Cue timing lines (with their settings), SRT cue numbers, inline VTT timestamps (`<00:00:02.000>`)
  and the timestamps of text and DOCX entries are not changed, byte for byte. Everything else
  (the header, NOTE blocks, cue identifiers and spoken text) is free text.

The report says how the file was read and counts its speakers, the speaker tags and spoken mentions
replaced, and any tags kept; a file that is not a transcript reports the speaker names replaced in it.

**File and folder names.** Every folder name and every file name (without its extension) in the
output tree is rewritten like free text: enabled patterns, spec entities, and also every cell value
a column rule replaced, so `reviews/Brambleworth Freight.txt` is written as `reviews/Org_A_5CF4.txt` in the readable style when
`Brambleworth Freight` is a blinded organisation (the pseudonym `[Org A #5CF4]` in the content). Names use the same pseudonyms as the content. Names are
also searched piece by piece between underscores (`backup_db01.example.com.txt`).
Names written as identifiers are read word by word: a name is split at `_`, `-`, `.`, spaces,
CamelCase changes and letter/digit changes, and a spec person or org name part, or a whole name, is
matched there in any case across those joins, so `consult_sample.srt`, `SampleTotal` and
`invoice-lee.sample.pdf` are blinded for the person `Lee Sample`. A lone word that is a dictionary
word, an honorific or role word, a keep term or a vocabulary form is not replaced in another case
(`report_value.txt` keeps `value`). A pseudonym that would touch a letter or digit of the name is
set off with `_` so it stays a whole token for
`blind reveal`. The audit agrees: a match on a word boundary of a name is a leak where the engine
replaces it, and a candidate (inside a longer word) otherwise. The report lists each renamed file
(`written as ...`). Two inputs whose blinded names coincide are refused (exit 2, nothing written).
Every pseudonym used in a name is in the reversal map, so names are as reversible as the content:
`blind reveal` restores file and folder names (see [below](#how-blind-reveal-reverses-a-blinded-file)).
Worksheet, defined and table names in a workbook are rewritten the same way (see below).

**XLSX workbooks.** Handled at the zip and XML level; every byte not rewritten is copied as it
was. Each worksheet is a table: the header row is found as above, and rules name a column by
`sheet` and `header` (a rule without `sheet`, or for a sheet or header the workbook does not have,
is an error). The column table above applies to every cell, with these workbook rules:

- **Strings.** Shared strings and inline strings are rewritten. A shared string used by several
  cells gets one treatment, the strictest: emptied if any cell using it is in a `drop` column, else
  `REDACTED` if any is in a `redact` column, else a pseudonym if any cell using it is
  pseudonymised, else free text, else kept. A shared string no cell uses (an orphan) is rewritten as free text too. In
  rich text, a pseudonym, or a match that spans formatting runs, is written into the first non-empty
  run and the other runs are emptied; otherwise each run keeps its formatting.
- **Numbers.** A number cell cannot hold text, so a number cell in a column a rule pseudonymises
  (`blind`, or `value` with a class) is renumbered: its digits get a same-length numeric `id`
  pseudonym (`4417` → `8203`; a decimal keeps its point and its number of decimal places; a widened
  stand-in adds its digits before the point), whatever the column's class. A column
  with no rule (or `unknown`/`value`) that fails closed still pseudonymises its text cells, but its
  number cells are left as written: a renumbered amount is a different, plausible number, which is
  silent corruption. Apply's report says so for that column (`N number cells left as written`),
  and a column of only numbers reads `identifier-like, but kept (numbers)` rather than
  pseudonymised; give it a rule to blind or keep it. A number cell whose whole value is a spec
  value is renumbered wherever it is.
  Booleans, errors and dates are never changed.
- **Drop and redact.** Columns are never removed from a worksheet, so formulas, merged cells and
  references stay valid: a `drop` column's data cells are emptied in place and its header stays; a
  `redact` column's data cells become `REDACTED`. Only text cells can be cleared this way, so a
  number, date or boolean in such a column, or a pivot or chart cache in the workbook (it repeats
  cell values that nothing would clear), means the workbook is not written (exit 1, listed with
  the reason). Blind such a column instead.
- **Sheet and defined names.** Worksheet names, defined names and table names are rewritten through
  the same name hook as file names (including the word-by-word reading above: `SampleTotal` and
  `Sample L (overdue)` are blinded, and formulas follow). Blinded worksheet names must stay distinct ignoring case, and
  every blinded name must keep the spreadsheet's naming rules; otherwise apply refuses (exit 2,
  nothing written). A cell, shared string, hyperlink text or `docProps/app.xml` sheet title whose
  whole text is a worksheet's name is written as that sheet's blinded name, so a contents sheet
  still names the right sheets.
- **Formulas** (cells, defined names, validation and conditional formats, tables, charts, hyperlink
  locations) keep their structure: references to a renamed sheet, defined name, table or table
  column follow the rename, quoted when the new name needs it, and string literals are free text.
- **Everything else** that can carry identifying text is free text: comments and their authors,
  threaded comments and people, `docProps/core.xml` (title, subject, creator, keywords,
  description, last modified by, category and the like), `docProps/app.xml` (company, manager,
  application, hyperlink base), `docProps/custom.xml` names and values, pivot caches (strings,
  field captions; numbers repeat the renumbering of their cells; `refreshedBy`, who last refreshed
  the cache, is replaced whole with a `Person` pseudonym like the core creator), pivot table captions, chart titles
  and caches, drawing text and shape names, header and footer text, validation prompts, filter
  values, and the targets of external relationships. Free text, in cells and everywhere else, goes
  through the same corpus-wide scan as CSV and JSON text (patterns, spec entities and recurring
  values), and cells under `keep` get only recurring values replaced, as in a CSV file. Table column
  names and pivot field names are rewritten like the header cells they repeat.
- Office's own linking IDs are rewritten wherever they are (see **Office structural IDs** below).
- **Fail closed.** Every other text run and attribute (connection strings, external link caches,
  query tables, custom XML) is scanned for spec entities, recurring values and every pattern shape
  (email, host, IP, GUID, MAC), including a pattern switched off in the spec; blind does not rewrite
  these parts, so it refuses rather than rewrites. Namespace, content-type and relationship-type
  URIs, Office's template IDs and worksheet addressing attributes (a row's or cell's `r`, `spans`, `ref`,
  `s`, `t`, `ht` and the like, which are references and sizes, never text) are format structure and are
  not scanned, as long as the value has the shape its position holds (see **OOXML structure** under
  `blind audit`: a URI on a host Office uses, a GUID or hex code, a cell reference, a number); any other value
  there (`<row r="1" spans="jane@corp.example.com">`) is scanned like the rest. One found there stops the
  workbook (listed and not written, exit 1), naming the part and element but never the value. So
  does a member that cannot be parsed, a cell without a reference, a zip that is not a workbook, a
  worksheet part that `xl/workbook.xml` does not list as a sheet, and two zip members with the same
  name (ignoring case), since only listed sheets get cell plans. A text cell value that somehow has
  no cell plan is read as free text, never copied.
  Members that are not XML are copied unread and listed in the report when they are fonts or
  printer settings, and images are handled as in a DOCX (placeholders unless `[images] keep =
  true`); any other (an embedded file or workbook, a macro, an ActiveX part) stops the workbook
  (listed and not written, exit 1), as in a DOCX. So does a saved thumbnail
  (`docProps/thumbnail.*`), a picture of the original sheet.

<a id="document-dates-and-zip-metadata"></a>**Document dates and zip metadata.** A DOCX or XLSX records
when it was made and edited. None of it names anyone, but it can tie a blinded file back to its
source, so after blinding every written DOCX and XLSX has these written as constants:

| Where | What | Written as |
|---|---|---|
| `docProps/core.xml` | `dcterms:created`, `dcterms:modified`, `cp:lastPrinted` | `1980-01-01T00:00:00Z` |
| `docProps/core.xml` | `cp:revision` (how many times it was saved) | `1` |
| `docProps/app.xml` | `TotalTime` (minutes of editing) | `0` |
| DOCX parts | `w:date` on tracked changes and comments, and any other `date` or `dateUtc` attribute in a Word namespace (`w16cex:dateUtc` in `commentsExtensible.xml`) | `1980-01-01T00:00:00Z` |
| XLSX parts | a threaded comment's `dT`; a pivot cache's `refreshedDateIso` | `1980-01-01T00:00:00Z` |
| XLSX parts | a pivot cache's `refreshedDate` (a serial day) | `29221` (the same day) |
| the zip | each member's DOS time and date in its local header and central directory record | 1980-01-01 00:00 |
| the zip | each member's extra fields (extended and NTFS timestamps, Unix owner IDs) | removed |
| the zip | the archive comment | removed |

The values are constants, not the time of the run, so the output still depends only on the input
and the same input gives the same bytes every time. A file is reported as changed when only these
were rewritten. `blind reveal` cannot restore them. Dates in the document's own text, in cells and
in custom properties are content, not package metadata, and are left as they are. To keep the
original dates and zip metadata, set `[metadata] keep_dates = true` in `blind.toml` (see
[`[metadata]`](policy.md#metadata)).

**Office structural IDs.** Word and Excel write IDs of their own into a package. They name no
person, but two kinds are treated differently:

- **Linking IDs** are random per document, so the same value in the original and the blinded file
  would link the two. `blind apply` rewrites every one, by its position (element and attribute),
  whatever the spec says: a GUID gets an `id` pseudonym (braces and case kept; it is in the map), a
  hex value a same-length hex value derived with HMAC-SHA256 under the corpus salt (same case; an
  8-digit value under `0x80000000` stays under it and non-zero, as Word requires of paragraph ids;
  not in the map, so `blind reveal` does not restore it), and anything else at such a position is
  replaced whole with an `Id` pseudonym. The same value gets the same replacement everywhere, so
  references between parts still resolve. The positions:
  - `w:rsid*` attributes (`rsidR`, `rsidRPr`, `rsidRDefault`, `rsidP`, `rsidDel`, `rsidSect`,
    `rsidTr`) and `val` on `w:rsid` and `w:rsidRoot` (settings.xml): edit-session ids;
  - `w14:paraId`, `w14:textId` (paragraphs, table rows), `w15:paraId`, `w15:paraIdParent`,
    `w16cid:paraId`, `w16cid:durableId`, `w16cex:durableId` (comments): paragraph and comment ids;
  - `wp14:anchorId`, `wp14:editId` (drawing anchors), `id` on `a16:creationId` (drawing objects);
  - `val` on `w14:docId` and `w15:docId` (the document's id), `w:nsid` (a list's id), `w:guid` (a
    building block's id) and `c16:uniqueId` (a chart series' id);
  - `ds:itemID` on `ds:datastoreItem` (customXml/itemProps*.xml) and `w:storeItemID` on
    `w:dataBinding` (a content control bound to that store);
  - any namespaced `uid` attribute (`xr:uid`, `xr2:uid`, `xr3:uid`, `xr10:uid`: worksheets,
    tables, table columns, filters, data validations, pivot tables, slicers);
  - `documentId` (its version prefix such as `8_` or `13_ncr:1_` is kept) and `xr10:uidLastSave`
    on `xr:revisionPtr` (workbook.xml);
  - `id`, `personId` and `parentId` on `threadedComment`, `id` on `person` (Excel threaded
    comments), `id` on `x14:cfRule` and the `x14:id` text that points at it (conditional formats).
- **Template IDs** are the same in every file made from the same template and are copied as they
  are: `id` and `vid` on `thm15:themeFamily` in a theme part (the theme's family and variant
  GUIDs), and `val` on `w:tmpl` (a list template's code).

**Output.** Delimiter, quoting, line endings and encoding (UTF-8 with or without BOM, UTF-16 with
BOM) are preserved; untouched bytes are written back exactly, and replacements are ASCII. Text in
any other encoding (8-bit bytes that are not valid UTF-8, with no byte-order mark) is refused by
`profile`, `plan`, `apply` and `reveal` with the reason `not UTF-8: save the file as UTF-8 and run
again`: it is listed as not written, and never guessed at or decoded. An 8-bit text file found in an
output tree is a leak in `audit`. A file with nothing to replace is copied byte for byte.
The reversal map goes to `.blind/map.json`, or to `--map-out <path>`, created with mode 0600.
It may not sit inside the output or an input. An existing map at that path is reused, so earlier
pseudonyms stay the same.

## How `blind run` chains the steps

`blind run <inputs> -o <out>` runs `blind plan`, `blind apply` and `blind audit` in turn, through
the same code as the commands themselves.

- **Plan** reuses `.blind/spec.json` as `blind plan` does: only what it does not cover goes to the
  analyst, and nothing does when it covers everything.
- **Stop for review.** When there was no saved spec, or the plan added a column rule, an entity or
  a question or classified a rule, `run` prints the spec (and what changed) and stops with exit 3
  before anything is applied. Review the spec, then run again: the spec is saved, so the next run
  goes on. `--yes` applies without stopping. A plan that adds nothing does not stop, so a second
  run on the same corpus is zero-touch.
- **Apply, then audit** with the same map (`--map-out <path>`, default `.blind/map.json`). Each
  round writes into a fresh private staging directory beside `<out>` (`.<out>.blind-stage-*`,
  mode 0700; the report names it `<out>`), and the audit reads that. Only the final round's tree
  reaches `<out>`, so a file an earlier round wrote under a name a later round changed (a value in
  the name became an entity) cannot survive next to its renamed copy. Into a missing or empty
  `<out>` that is one rename; into a directory that already holds files, each staged file replaces
  the same path and nothing else is touched, as `blind apply` does. Files already in `<out>` from
  an earlier run are never removed (the audit does not read them either); `run` warns when one sits
  where an input was written before. A round whose apply refuses or fails writes nothing to `<out>`.
- **The run record.** `.blind/run.json` (mode 0600) lists each input and the path it was written
  under, for every input not written the reason, and the final audit's status per output file
  (`clean`, `candidates` or `leak`), with the rounds run and the exit status. It holds paths and
  statuses, no values: a reason that quotes a worksheet name or a token of the file has it masked
  (`Qu***12`), always, whatever the terminal or `--show-values`. The input paths are real: it
  stays in `.blind/` with the map, not in `<out>`.
- **`--accept-leaks`** closes the loop with no human and no model. While the audit finds a leak,
  its report goes to `blind plan --from-audit --accept-leaks` (see [above](#feeding-the-audit-back-into-the-spec)),
  and apply and audit run again (into a new staging directory) with the same map. At most 3 rounds in all; it stops
  early when the audit finds no leak, or when accepting changed nothing (another round would find
  the same leaks). Only leaks are decided: candidates still need a human. The table printed for each
  round is the audit's own.
- **Exit status** is the last audit's: 0 clean, 1 candidates, 2 leak. It is at least 1 when plan or
  apply left inputs out (they are listed). 3 means `run` stopped for review, or a step refused or
  failed (a usage error, an invalid spec, an apply refusal), and nothing was audited; it is never
  2, which means a leak was found.

## How `blind reveal` reverses a blinded file

`blind reveal <path> [--map <map.json>]` takes a blinded file, or a blinded tree, and the map
`blind apply` wrote (default `.blind/map.json`). It needs no salt and no spec.

- **What is restored.** Every pseudonym the map records, in the content and in folder names and
  file names (not the extension, which apply never changes), is replaced with the original value
  the map records for it. That value is one written form per identity, so an alias or a case
  variant comes back as that recorded form, and a number that apply had to write as a JSON string
  stays a string. A pseudonym is matched as a whole token (not beside a letter or digit, not
  inside a longer dotted name; `_` separates tokens, as in blinded file names), longest first.
  Both forms of a readable pseudonym are restored: the name-safe twin wherever it stands in a name,
  sheet, defined name or URL. A form comes back as the value the map records, so a sheet named
  `Org_A_5CF4` is restored as `Brambleworth Freight`, not the shorter `Brambleworth` the input had.
  Text that happens to equal a pseudonym is restored too. Dropped and redacted columns are not in
  the map: they stay as apply left them (absent, or `REDACTED`). Their values recur elsewhere all
  the same, and a recurrence is in the map like any other.
- **First and last name pairs.** In a CSV or TSV row, a cell that is the surname side of a person's
  stand-in (map entries `person-given` and `person-family`) is restored together with the nearest
  cell of the same row that is the given-name side, before it first, each to the name as written
  ([first and last name columns](#first-and-last-name-columns)). In the compact style the surname
  side is a bare tag (`CA35`), so a row that happened to hold `Person` and `CA35` in two unrelated
  cells would be read as such a pair; the letters and readable sides (`DRTCK`, `#CA35]`) cannot
  occur otherwise.
- **Formats.** CSV/TSV cell by cell (a restored value that needs quoting is quoted), JSON and JSONL
  string by string (spliced in, the rest of the text unchanged), and text (`.txt`, `.md`, `.log`, and the
  `.vtt` and `.srt` transcripts, read as text), with the file's encoding kept. XLSX and DOCX are restored at the zip and XML level in exactly the
  places `blind apply` rewrites (every other byte is copied): cells, shared and inline strings,
  formulas, comments, metadata, pivot and chart caches; paragraphs (tracked insertions and
  deletions each in their own revision), field instructions, drawing text, authors and document
  properties. Rich text is read as one text, so a pseudonym that an editor split across runs is
  restored too: the original goes into the run where the pseudonym starts and the rest of the
  pseudonym is removed from the later runs. Runs, rows, cells, paragraphs and formulas are never
  added or removed. Worksheet, defined and table names are restored with every formula,
  hyperlink, structured reference and pivot source that names them, and a renumbered number gets
  its digits back with its decimal point where it was. Values replaced whole (authors, creator,
  company) come back from the map. Text apply merged into one run when a name crossed runs stays
  in that run, and a phonetic guide apply emptied stays empty. A defined name blinded from part of
  an identity comes back as the whole recorded form, with each character a defined name cannot
  hold written `_` (`Avery_Total` returns as `Avery_Quill_Total`), the same in every formula. A
  workbook or document is revealed whole or not at all: a member that cannot be read, a restored
  worksheet name the spreadsheet would refuse, two worksheet or defined names that would reveal to
  one name, or a pseudonym that reads differently with tracked changes accepted and rejected
  refuses the file. Office's own linking IDs (`w:rsid*`, paragraph IDs, `xr:uid` and the rest under
  **Office structural IDs**) are not identities: reveal leaves them as `blind apply` wrote them,
  even the GUIDs the map records, and does not restore the originals. Other formats have no reversal path: a single file is refused
  (exit 2); in a tree it is listed and not revealed (exit 1). A file that does not parse, or is
  refused as above, is treated the same way. Two keys of one JSON object, or two files, that would
  reveal to the same name are refused (exit 2, nothing written).
- **Where it goes.** Revealed files hold the original values, so they are secrets like the map.
  They are written under `.blind/revealed/` (or `-o <dir>`), with each file's revealed name and
  path, folders mode 0700 and files mode 0600 (created that way, never changed afterwards). `-o`
  may not be inside or around the tree being revealed, nor in the folder that holds a blinded
  file (except under `.blind/`), so revealed output is never mistaken for blinded output. An
  existing revealed file is not replaced without `--force`. The report names files by their
  blinded paths only.
- **Exit status.** 0 everything revealed; 1 some files not revealed (listed); 2 refused (usage
  error, a missing or invalid map, a destination rule above), nothing written.

## How `blind forget` and `blind purge` remove what blind keeps

`.blind/` accumulates originals: the map records every value blinded, the spec names entities, the
profile carries sample values, and `.blind/revealed/` holds whole revealed files. Two commands
remove them. Neither encrypts anything or sets an expiry; neither prints a value.

`blind forget <value...> [--map <map.json>] [--yes]` removes one data subject. Each value is a
written form (a name, an email, an ID); values are compared after Unicode NFKC folding, ignoring
case and runs of white space. For the values given, forget:

- **Spec.** Removes every entity in `.blind/spec.json` whose `canonical` or one of whose `aliases`
  is a value. Its canonical form, its aliases, and each of its `parts` that no remaining entity
  uses (a shared surname stays) are forgotten with it. Column rules, questions, `seen` and
  `redact` are not edited (a `redact` entry is a salted fingerprint and holds no value). When a
  value given is still somewhere in the rewritten spec (a column's file name, a question, another
  entity's alias), forget says so (by position, not by value) and exits 1: edit it by hand. A spec
  that does not validate stops forget (exit 2) before anything changes.
- **Map.** Removes every entry of the map (`.blind/map.json`, or `--map`) that records any of
  those forms, by written or canonical form, and the host-label and email-local entries only the
  removed hosts and emails used. `blind reveal` then leaves the subject's pseudonyms in place.
- **Profile.** Removes every sample value, sample sentence, sample line, outline heading and speaker
  in `.blind/profile.json` that contains any of those forms. When a file path, sheet name, column
  header or key path in it contains one, the whole profile is deleted instead (those names are its
  structure); the next `blind profile` or `blind plan` writes it again.
- **Run record.** Deletes `.blind/run.json` when an input path in it contains one of those forms.
- **Revealed files.** When anything above matched, deletes the whole `.blind/revealed/` tree.
  When nothing did, the tree is kept: `blind reveal` restores map entries only, so a value nothing
  records was never revealed, and a mistyped value deletes nothing. Revealed files are full
  originals, and finding every mention of a subject in them is the job blinding does, not one to
  approximate here. Run `blind reveal` again afterwards: with the forgotten entries gone, the
  subject stays pseudonymised in the new revealed copies. Files revealed elsewhere with
  `blind reveal -o` are not known to blind: delete them yourself.

Rewritten files are written through a fresh 0600 temp file and a rename. Every file is read and
checked before any is changed, and the spec is changed last: if a write fails part-way (exit 2,
saying some files may have changed), the same command run again still finds the entity and every
form. If the inputs still contain the subject, the next `plan` or `apply`
records it again, so remove it from the inputs first. The salt is not changed: pseudonyms stay the
same, and whoever holds `.blind/salt` can still test a guessed value against one (`blind init
--force` replaces the salt, at the cost described under [`redact`](#redact)). Blinded output
already shared is not changed by anything blind does.

`blind purge [--map <map.json>] [--yes]` removes every file that holds originals or reverses
pseudonyms: the map (`.blind/map.json`, or `--map`, which must parse as a map so a mistyped path
never deletes another file), `.blind/profile.json`, `.blind/run.json`, `.blind/revealed/`, and
the temp copies of the map, profile, run record and spec an interrupted write left in `.blind/`. It
keeps `blind.toml`, `.blind/salt` and `.blind/spec.json` (use `forget` to take a subject out of
the spec, or delete it and plan again). Afterwards `blind reveal` finds no map and refuses (exit
2), so nothing blinded so far can be reversed with blind, and `blind audit` needs `--map` with
some other map. The next `blind apply` starts a new map: with the same salt, compact pseudonyms
come out the same, and readable ones keep their `#tag` but may be given other letters. With
nothing to remove, purge says so and exits 0.

Both commands first print what they would remove (file names and counts). They go ahead with
`--yes`, or when a person at a terminal types `yes`; otherwise nothing changes and they exit 2.

- **Exit status (forget).** 0 forgotten; 1 nothing under `.blind/` recorded the values (nothing
  changed, revealed files kept; a value still in the spec is said too), or a value is still in the
  spec; 2 refused (usage, an empty value, not confirmed, an unreadable map, spec or profile),
  nothing changed, or a write failed part-way (said so).
- **Exit status (purge).** 0 removed, or nothing to remove; 2 refused (usage, not confirmed,
  `--map` not a map), nothing removed.

## How `blind audit` checks the output

`blind audit <out>` reads `.blind/spec.json` and the map (`.blind/map.json`, or `--map <path>`)
and checks the output tree as it is on disk, independently of how `blind apply` wrote it. It runs
up to three layers, mechanical, semantic, then model; the report lists the layers run.

- **What is read.** Every entry under `<out>`, hidden ones included. Each file's raw bytes are read
  as Latin-1, UTF-8 and UTF-16 (both byte orders, both alignments), and each of those again with
  XML character references, `%XX` escapes and backslash escapes undone. Zip archives (xlsx, docx,
  anything starting `PK`) are opened recursively, up to 8 levels deep. The end-of-central-directory
  record must end the file, as `blind apply` requires; an archive whose comment ends in a second
  well-formed record (which could point the audit at a fake directory) is not opened: its raw bytes
  are still searched and it is reported as not read in full. File, directory and member
  names are read too. Symbolic links are not followed.
- **What it looks for.** Every spec entity form (canonical, aliases, parts; `vocabulary` excepted),
  every original value in the map (surface and canonical form), every word of a multi-word person
  value in the map found alone (a given name or surname the spec did not list, 3 letters or more,
  whole words only), and every match of an enabled pattern that is not a pseudonym. A lone word of a
  blinded person's name in the engine's case for a single-word form (capitalised, or an exact short
  acronym) is a `leak`; in another case, a `candidate`; one that is also a dictionary word or a keep
  term is a `candidate` in that case and is not reported otherwise. One in a detected CSV/TSV or
  worksheet header cell, a table column or pivot field name repeating one, or a JSON structural key
  is a `candidate` too: blind keeps a column's name there by design. Text counts as a pseudonym only
  when the map issued it: a whole pseudonym in either style or its name-safe twin, or a host or
  email pseudonym built from `host-` labels and `user_` local parts the map holds. A real value
  that merely has a pseudonym's shape (`Person_1A2B`, `[Client A #1A2B]`, `host-1a2b.net`, an RFC
  5737 address) is checked like any other text. Pseudonyms from an earlier map are still
  recognised: `blind apply` with an earlier map carries its entries into the map it writes, so
  audit with that map (or pass `--map` with the one that issued them). Text that is a pseudonym or a `vocabulary` form is never a finding,
  and neither is a pattern match made only of pseudonyms and punctuation (a blinded file name whose parts are
  all pseudonyms and `_`, such as a name-safe twin joined to an email pseudonym). File and directory names are also read piece by
  piece between underscores, as `blind apply` reads them, and a file's or zip member's extension is read on its own
  (`word/_rels/document.xml.rels` is not a host).
- **Redacted values.** When the spec has [`redact`](#redact) entries, the audit reads
  `.blind/salt` and fingerprints the output's text the way `blind apply` does (every stretch of a
  listed length with no letter or digit right before or after it, in each file and zip member, and
  in an XML member's text with entities resolved). A value whose fingerprint is listed is a `leak`
  of class `redact`, shown masked, whatever its shape: apply writes each one as `REDACTED`, so one
  still there means apply missed it. Without the salt, the audit adds a general `candidate` saying
  the redact entries were not checked.
- **OOXML structure.** In the members of an OOXML package (a zip with `[Content_Types].xml`), the
  values in these attribute positions are format structure and are not read: namespace
  declarations (`xmlns`, `xmlns:*`), `ContentType` on `Default`/`Override` in `[Content_Types].xml`,
  `Type` on `Relationship` in a `.rels` member, `mc:Ignorable` prefix lists, and `uri` on `ext`,
  `compatSetting`, `graphicData` and `schemaRef`, `fmtid` on `property` in `docProps/custom.xml`, and the
  template IDs listed under **Office structural IDs** above (`id` and `vid` on `thm15:themeFamily`
  in a theme part, `val` on `w:tmpl`), and the worksheet addressing attributes the engine leaves as
  written (`r`, `spans`, `ref`, `sqref`, `s`, `t`, `ht`, `width` and the like). A position is exempt
  only when its value also has the shape it holds, checked by the same function `blind apply`
  uses, so the two agree: an `http` or `https` URI with no `@` whose host is one real Office
  packages use (`schemas.openxmlformats.org`, `purl.oclc.org`, `schemas.microsoft.com`, `www.w3.org`,
  `purl.org`, and `customooxmlschemas.google.com`, which Google Docs writes; the whole host, no port
  or subdomain), or an Office `urn:schemas-microsoft-com:` urn (or a GUID, for `uri`), a MIME
  type for `ContentType`, XML prefixes for `mc:Ignorable`, a GUID for `fmtid` and the theme ids, a
  hex code for `w:tmpl`, cell references, rows and spans for `r`, `ref`, `sqref`, `spans`,
  `topLeftCell` and `activeCell`, a cell or formula type for `t`, and a number or boolean for the
  rest. Any other value there (`<row r="1" spans="jane@corp.example.com">`,
  `xmlns:x="mailto:jane@corp.example.com"`, a namespace on a custom host such as
  `xmlns:x="http://db01.corp.example.com/ns"`) is read like any attribute, and `blind apply`
  refuses the package when it holds a spec value or a pattern match. `schemas.openxmlformats.org`,
  or a theme's GUID, in document text or any other attribute is still reported, and so is an
  external relationship's `Target`. The semantic layer skips the same values. Office's linking IDs are NOT exempt from the mechanical layer: `blind apply`
  replaces the GUID-shaped ones with pseudonyms in the map, so one left in place is not a pseudonym
  and is a `pattern:guid` leak, and an original put back is a map leak. The hex-shaped ones match
  no mechanical pattern; the semantic layer skips every linking position (its hex finder would
  otherwise report each rsid and paragraph id). The audit cannot tell a rewritten hex id from an
  original one without the salt.
- **Addresses.** With the `address` pattern on, a street address that survives (a house number
  and street suffix left beside a pseudonym token included) is a `pattern:address` leak, read by
  the same finder the engine uses; `--accept-leaks` accepts one as a `location` entity.
- **Secrets.** With the `secret` pattern on, a match that survives in document text is a
  `pattern:secret` leak: the whole text of a plain file (read with the keyword reach, except
  CSV/TSV and JSON, where each value stands alone as the engine reads it) and the text of an XML
  member's elements (runs of a paragraph joined, entities undone). Markup, attribute values, file
  names, images and other binary content are not read for secrets: they are not document text, and
  random bytes look like keys. `--accept-leaks` accepts one as `redact` ([`redact`](#redact)): from
  the next apply it is written as `REDACTED`, and it is stored in neither `spec.json` nor `map.json`.
  A spec from before this change may hold a secret accepted as an `id` entity; delete that entity
  by hand (accepting it as `redact` is refused while it is there), and the next apply drops its map
  entry.
- **Kept hosts.** A host name under a domain in the `blind.toml` keep list is not reported: the
  engine keeps it because the policy says to. An invalid `blind.toml` stops the audit (exit 3).
- **`leak`**: a whole-word survivor in the case the engine would have replaced; in a CSV/TSV
  output, a column the spec drops that is still there, or a column the spec redacts (treatment
  `redact`, or class `secret` under `blind`) with a cell that is neither empty nor `REDACTED`; and a
  CSV/TSV column the spec does not keep, drop or redact whose written values are licence plates or
  usernames/handles by the heuristic's column test ([Plates, handles and phones](#re-planning-with-a-saved-spec)),
  class `id`, reason `... is written as licence plates in clear (shape: plate, 100%)`.
- **`candidate`**: a case, accent or width variant; a value inside a longer word (4 characters or
  more); a value under 3 characters; a whole value from the map that blind never recurs (the
  engine's own rule: only dictionary or field-label words, under 3 letters and digits, or a spec vocabulary form);
  a pattern match, spec entity or map value inside a cell of a CSV/TSV column the spec keeps (the
  reason ends "kept by rule"; only for a table read as UTF-8); a host label or email local part of a blinded value; a column
  the spec declares `unknown` (unless it is dropped, redacted or scanned, which is a decision; a `scan` column is audited as free text, never explained away as vocabulary); a CSV/TSV column with no spec rule; an unanswered spec question; and
  anything the audit could not read in full (undecodable or encrypted archive members, binary
  content, images, symbolic links, unreadable files).

- **Semantic layer.** A candidate finder that does not rely on the spec's entities or the map. It
  reads the same files, names and zip members (an XML member as its text, with runs joined so a
  name split across runs is one phrase, and its attribute values) and reports as a `candidate`:
  identifier-shaped tokens (a hex run of 6 or more with a digit and a letter; 4 or more digits mixed
  with letters, such as `PRJ-48213`; a run of 10 or more digits, not the fraction of a decimal
  number), Title-Case phrases of two or more words, email and host shapes, IPv4/IPv6, GUID and MAC
  shapes (`semantic:ip`, `semantic:guid`, `semantic:mac`), and lone capitalised
  words (`semantic:name`: a given name or nickname the spec missed). A lone word is a Title-Case
  word of 3 or more letters that is not part of a longer Title-Case run, not in the built-in
  dictionary, not a keep or vocabulary term, and not sentence-initial (after a line start, a
  heading or bullet marker, `.`, `!`, `?` or a colon), unless the same word also stands
  mid-sentence elsewhere in that file. A month or weekday abbreviation written with its dot (`9
  Feb.`) is not one. Lone words are looked for only in a part's own decoding, never in binary
  content or an archive's own bytes. Left out: anything
  that is a pseudonym; values equal to a `blind.toml` keep term, a `vocabulary` entity form or a
  value of a column the spec classifies as `vocabulary` (CSV/TSV and JSON); the spec's own headers
  for that file; hosts under a keep-list domain; ISO 8601 timestamps; file extensions (`notes.md`
  is not a host); and format structure in XML (namespace and schema URIs, revision and paragraph
  ids, colours, fonts, content types). A Title-Case run is split at keep and vocabulary terms, and
  a leading function word (`The`, `In`, ...) is dropped, so `The Spring Planning Review` with that
  term in the vocabulary is explained. Candidates are listed once per value per file (the first
  place, with how many places), at most 200 per file, then one line counting the rest. The email,
  host, IP, GUID and MAC shapes are reported whatever the spec's `patterns` say, so a pattern turned
  off by mistake cannot read as `clean`; an address equal to or inside a keep term (an exact address
  or a CIDR range such as `10.2.0.0/16`) is kept, and an address counts as a pseudonym only when the
  map says the engine issued it (the RFC 5737 pool is also where synthetic inputs live). The layer
  only adds candidates: it never removes or downgrades a mechanical finding.

- **Model layer.** Runs unless `--no-model`, `privacy.mode = "none"`, or there is no `blind.toml`
  (each said on stderr). The auditor model is `[models.auditor]` in `blind.toml`; when that table is
  absent the analyst's backend is used with the auditor's own prompt, and the report and stderr say
  so. Its system prompt casts it as the subject of the documents, trying to recognise itself. What
  it is sent follows the privacy mode:
  - `local-only`: the blinded output's text (never the inputs), read as the semantic layer reads it
    (zip members recursively, XML as its text and attribute values), plus each file and member name,
    cut into lines of at most 120 characters (at whitespace where possible) and sent in chunks of at
    most 8 kB, each with the policy. Binary content is not sent and is listed under "not sent".
  - `profile-only`: only the profile of the output tree (`blind profile <out>`, with every sample,
    outline and speaker list left out and every name tokenised) and the policy without its keep
    list (see [Privacy modes](#privacy-modes)), in one call. It
    carries no value, so the model has nothing to quote: this layer adds little in that mode.
  The reply is `{"candidates": [{"line" | "file", "quote", "reason"}]}`: the line index sent (or
  the file token), the quoted text (at most 120 characters), and a reason from `person`, `org`,
  `host`, `email`, `id`, `location`, `context`. Each becomes a `candidate` with source `model` and
  class `model:<reason>`, located at the quote (or at the line when the quote is not on it; under
  `profile-only`, in the file the token names, without a position when the quote is not found). The
  model can only add: an empty list, or any claim that the output is clean, changes no finding and
  no status. A reply that names a line or file that was not sent is rejected whole, and that chunk
  is not checked; a reply that fails the schema twice, or a call that fails, stops the layer. Each
  is itself a candidate (`model:unchecked`, file `(model)`) saying which chunks were not checked,
  so the report is not `clean`; the other layers' findings stand. A
  call refused before sending (the privacy mode, endpoint or key setting, or under `profile-only`
  a map value or spec entity form in the policy's description or examples without
  `--send-policy-anyway`) exits 3 and nothing is printed. The JSON report's `model` field gives the backend, model, mode, what was sent, the
  number of chunks and accepted answers, and what was not sent.
- **The summary line says whether the model read anything.** `layers run:` lists only layers that
  read the output. A model layer that did not is named after it, and the JSON report's `modelLayer`
  field (`status`, `host`, `reason`; additive) says the same: `ran` (no clause); `partial` (some
  chunks answered, then a call failed); `unreachable` (no usable reply: connection refused, timeout,
  HTTP or backend failure), printed `layers run: mechanical, semantic; model: not reached
  (127.0.0.1:11434)`; `rejected` (the endpoint answered but no reply passed the schema twice);
  `skipped` (`--no-model`, no `blind.toml`, or `privacy.mode = "none"`), printed `model: skipped
  (--no-model)`. Failed layers appear in `layers` as `model (unreachable)` and so on. Only the
  endpoint's host and port are printed, never credentials, path or query. A failed layer still adds
  its `model:unchecked` candidate, so the status is never `clean`. `blind run` prints the same line,
  and a `blind bench` report carries `audit.modelLayer` and the same clause (the bench always skips).

Status is `leak` if any leak, else `candidates` if any candidate, else `clean`. Exit status: 0
clean, 1 candidates, 2 leak, 3 the audit could not run (a usage error, a missing or invalid spec or
map, an invalid `blind.toml` (a missing one is not an error), or a model call the privacy mode, endpoint or key setting refuses; nothing
audited). The report (a table, or `--json`) gives file, zip member, byte offset and
line, class and a masked value: the first two characters (never more than half), `***`, and the
length. `clean` needs zero leaks, zero candidates of either layer and zero declared unknowns. It
means only that these checks found nothing they look for; it is not a guarantee that nothing
identifying remains.

## Profile

```json
{
  "version": 1,
  "sampleCount": 3,
  "files": [
    { "path": "staff.csv", "format": "csv", "size": 2048 },
    { "path": "tickets.json", "format": "json", "size": 4096 },
    { "path": "notes.md", "format": "markdown", "size": 512 },
    { "path": "standup.vtt", "format": "vtt", "size": 1024 }
  ],
  "tables": [
    {
      "file": "staff.csv",
      "headerRow": 1,
      "columns": [
        {
          "header": "Owner",
          "stats": {
            "count": 40, "distinctRatio": 0.6, "digitRatio": 0, "dictionaryRatio": 0.05, "meanLength": 11.2,
            "detectorRates": { "ip": 0, "email": 0, "host": 0, "guid": 0, "mac": 0, "address": 0, "numericId": 0 },
            "samples": ["Avery Quill", "Robin Example", "Sam Placeholder"]
          }
        }
      ]
    }
  ],
  "jsonKeys": [],
  "documents": [
    { "file": "notes.md", "outline": ["Overview", "Next steps"], "sampleSentences": ["Avery Quill will migrate db01.example.com on Friday."] }
  ],
  "transcripts": [
    { "file": "standup.vtt", "speakers": ["Avery Quill", "Robin Example"], "sampleLines": ["Robin Example: the demo moved to Tuesday."] }
  ],
  "cooccurrence": [
    { "a": { "file": "staff.csv", "header": "Owner" }, "b": { "file": "tickets.json", "jsonPath": "$.items[*].assignee" }, "shared": 7 }
  ]
}
```

All eight top-level fields are required; the arrays may be empty.

**Privacy limits.** Every string taken from document content (`header`, `sheet`, `samples`,
`outline`, `sampleSentences`, `speakers`, `sampleLines`, and `header`/`sheet` in a co-occurrence
location) is at most **120 characters** (counted as Unicode code points). The profiler truncates
before writing; the validator rejects anything longer. File paths and JSON key paths (`path`,
every `file`, `jsonPath`) are document text too and also at most 120 characters, but they are
never cut: the profiler leaves a file with a longer path or key path out of the profile and lists
it under "not profiled". `samples`, `sampleSentences` and `sampleLines` each hold at most
`sampleCount` items, and every list of excerpts (`outline` and `speakers` too) at most **100**.
The profile has no field for raw document text, and co-occurrence pairs carry counts, not the
shared values.

### `version`

Always `1`.

### `sampleCount`

Integer, 0 to 100. `k`, the most sample values any one column, key, document or transcript carries.
`0` means statistics and headers only. A larger `[profile] samples` or `--samples N` is capped at
100, with a note. Example: `5`.

### `files`

Every input file. Each entry:

| Field | Type | Meaning |
|---|---|---|
| `path` | string, 1 to 120 characters, unique | Path relative to the input root. Example: `"staff.csv"`. Every `file` elsewhere in the profile must be one of these. |
| `format` | `csv` \| `tsv` \| `json` \| `jsonl` \| `xlsx` \| `docx` \| `text` \| `markdown` \| `log` \| `vtt` \| `srt` | The file's container format. `vtt` and `srt` are decided by content, so a `.txt` file holding WebVTT is `vtt`. A transcript-shaped DOCX or text file keeps `docx` or `text` here and also appears under `transcripts`; a DOCX that is not transcript-shaped appears under `documents`. |
| `size` | integer, 0 or more | Size in bytes. Example: `2048`. |

### `tables`

One entry per table (a CSV/TSV file or a worksheet).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `file` | string, 1 to 120 characters | yes | The file the table is in. |
| `sheet` | string, at most 120 characters | no | Worksheet name, for workbooks. |
| `headerRow` | integer, 1 or more | yes | 1-based row number of the header row. |
| `overflowRows` | integer, 1 or more | no | CSV/TSV only: data rows wider than the header (a stray delimiter). Their extra cells are counted in the last column. Absent when 0. |
| `columns` | array of `{ header, stats }` | yes | `header` (string, at most 120 characters, may be `""`) and its statistics. |

### `jsonKeys`

One entry per JSON or JSONL key path, in the order first seen in the file.

| Field | Type | Meaning |
|---|---|---|
| `file` | string, 1 to 120 characters | The file. |
| `path` | string, 1 to 120 characters | The key path. Example: `"$.items[*].ref_code"`. |
| `stats` | stats | Statistics over the values at that path. |

#### Key paths

- `$` is the document root; in JSONL, the root of each line, so every record shares its key paths.
- `.name` for a key made of letters, digits and `_` that does not start with a digit; any other key
  is written `["key"]`, JSON-quoted (`$["first name"]`).
- `[*]` is every element of an array, so an array of scalars is one column (`$.records[*].tags[*]`).
- A key that is itself a record identifier is written `.*`, so an object keyed by record IDs is one
  set of columns rather than one per record (`$.users.*.name`), and its keys are the column `.*~`
  (`$.users.*~`). A key is a record identifier when it is all digits, has 4 or more digits
  (`u-1001`, a date), is hex of 6 or more with a digit (`a3f9c2`), or is a GUID, an email address
  or an IPv4 address. Field names such as `sha256` or `line1` are not.

Strings and numbers (as written) are the values a key path's statistics are computed over; `true`,
`false` and `null` are not counted, but the key path is still listed.

### stats

Shared by table columns and JSON keys. All fields required.

| Field | Type | Meaning |
|---|---|---|
| `count` | integer, 0 or more | Number of non-empty values. Example: `40`. |
| `distinctRatio` | number, 0 to 1 | Distinct values ÷ `count`. Example: `0.6`. |
| `digitRatio` | number, 0 to 1 | Share of characters that are digits. Example: `0.8`. |
| `dictionaryRatio` | number, 0 to 1 | Share of words found in the dictionary. Example: `0.05`. |
| `meanLength` | number, 0 or more | Mean value length in characters. Example: `11.2`. |
| `detectorRates` | object `{ ip, email, host, guid, mac, address, numericId, plate, handle, phone }`, each 0 to 1 | Share of values each shape detector matched. All keys required but `address`, `plate`, `handle` and `phone` (absent from profiles written before they existed). `ip` (IPv4), `email`, `host`, `guid`, `mac` and `address` (a street line such as `12 Sample Lane`, with or without a unit and `City ST ZIP`) count values that contain the shape (a `host` only under the engine's host rule: three or more labels, or two under a known suffix, so `msg.reply` is not one); a column where at least 80% of values hold an address is classed `location` without a model, and blinded when `location` is sensitive; `plate`, `handle` and `phone` count values of the column shapes described under [Plates, handles and phones](#re-planning-with-a-saved-spec), codes sharing a letter prefix excluded; `numericId` counts values that are wholly an optional short letter prefix and 4 or more digits (`004417`, `ACCT-000123`), except Unix times (10 or 13 digits in 2000-01-01..2100-01-01) in a column where ≥ 80% of values are such times, and XLSX cells with a date or time number format, which are measurements and never count. |
| `samples` | array of strings, each at most 120 characters, at most `sampleCount` items | Example values, quoted as data. |

### `documents`

One entry per prose document (text, Markdown, logs, DOCX).

| Field | Type | Meaning |
|---|---|---|
| `file` | string, 1 to 120 characters | The file. |
| `outline` | array of at most 50 strings, each at most 120 characters | Headings, in order. Empty under `profile-only` (see [Privacy modes](#privacy-modes)). |
| `sampleSentences` | array of strings, each at most 120 characters, at most `sampleCount` items | Example sentences. |

### `transcripts`

One entry per transcript (VTT, SRT, or a DOCX or text file detected as transcript-shaped).

| Field | Type | Meaning |
|---|---|---|
| `file` | string, 1 to 120 characters | The file. |
| `speakers` | array of strings, each at most 120 characters | Speaker names as written, in order of first appearance, at most 100 (a note says when more were left out). Empty under `profile-only`. The heuristic analyst proposes each as a `person` entity, with its name parts. |
| `sampleLines` | array of strings, each at most 120 characters, at most `sampleCount` items | Example turns, `Speaker: text`, spread evenly through the transcript. |

### `cooccurrence`

Pairs of locations that share values, which suggests they hold the same kind of thing.

| Field | Type | Meaning |
|---|---|---|
| `a`, `b` | location | Each `{ file, sheet?, header }` for a table column or `{ file, jsonPath }` for a JSON key; exactly one of `header` and `jsonPath`. `file` and `jsonPath` are at most 120 characters, like every other path. |
| `shared` | integer, 1 or more | Number of distinct values present in both. Example: `7`. |

### How `blind profile` builds it

`blind profile <inputs...>` (run it in the directory that holds `blind.toml`, which it needs for
the sample count and the privacy mode) reads CSV (`.csv`), TSV (`.tsv`, `.tab`; the delimiter is sniffed from the first line like CSV, and tab wins a tie, so a pipe-delimited `x.tab` splits on `|`), JSON (`.json`), JSONL
(`.jsonl`, `.ndjson`), XLSX workbooks (`.xlsx`), plain text (`.txt`, `.text`), Markdown (`.md`, `.markdown`), logs (`.log`),
WebVTT (`.vtt`) and SRT (`.srt`) transcripts, and DOCX (`.docx`) files, writes `.blind/profile.json` (mode
0600) and prints it as a table, with values masked unless the output is a terminal or
`--show-values` is given; `--json` prints the JSON, unmasked, instead. `k` is `[profile] samples` in
`blind.toml`, or `--samples N`. When `samples` is unset, `k` follows `[privacy] mode`: 5 under
`local-only` and `none`, 0 (headers and statistics only) under `profile-only`, where `blind.toml`
may not set it above 0 and any samples a `--samples N` run collects are left out (below).

- **Paths.** Directories are walked recursively in sorted order; `path` is relative to the input
  directory, or the file name for a file named directly. Hidden entries, symbolic links, files in
  other formats, files whose declared encoding (a UTF-8 or UTF-16 byte-order mark) is malformed and CSV or JSON files that do not parse are left out of the
  profile, listed under "not profiled", and the command exits 1. blind's own `.blind/` and
  `blind.toml` are skipped without comment.
- **Long paths.** `path` is never truncated, because the spec and the engine need it exact. A file
  whose profile path is over 120 characters is left out and listed under "not profiled" instead.
  Every other document-derived string (headers, samples, outline, sentences) is cut as below.
- **Key paths.** JSON key paths, like file paths, are never truncated; a JSON file with a key path
  over 120 characters is left out and listed under "not profiled".
- **Workbooks.** Each worksheet is a table with its `sheet` name, read the way `blind apply` reads
  it (shared strings resolved, numbers as written). Chart sheets have no table. A workbook that
  cannot be read in full is left out and listed under "not profiled".
- **Header row.** The earliest of the first 20 rows that fills more than half the table's width
  and whose filled cells are mostly text (contain a letter and are not a number). Rows above it,
  such as a title, are ignored. When no row qualifies, row 1 is used and a note says so.
- **Statistics.** Over the non-empty cells below the header. Words are runs of two or more letters,
  looked up in a small built-in English word list. Ratios are rounded to four decimals.
- **Samples.** Up to `k` distinct values per column, spread evenly through the column in file order
  (no randomness, so the same corpus gives the same profile). Every excerpt has whitespace collapsed
  and is cut to 120 characters, ending in `…` when cut.
- **Documents.** The outline is the first non-empty line, then, for Markdown, each heading (fenced
  code is skipped), at most 50 entries. Sample sentences are up to `k` distinct sentences spread
  evenly through the document; for logs, each line is one sample. Under `profile-only` the outline
  and the sample sentences are left out (empty arrays) and a note says how many documents they
  were left out of.
- **Transcripts.** Found by content, as `blind apply` finds them
  ([transcripts](#transcripts-in-apply)). A VTT, SRT or transcript-shaped text or DOCX file gets a
  `transcripts` entry; a transcript-shaped text file is also profiled as a document. A `.vtt` or
  `.srt` file that is not a transcript is listed under "not profiled". A DOCX that is not
  transcript-shaped is profiled as a document, from its paragraphs read as text. Under `profile-only` the speaker list and the sample lines are left out
  (empty arrays) and a note says how many transcripts they were left out of.
- **Co-occurrence.** Every pair of table columns or JSON key paths, in the same or different files, whose distinct
  values (compared case-insensitively, trimmed) overlap by more than half of the smaller column's
  distinct values.

## Privacy modes

`[privacy] mode` in `blind.toml` (every key of that file is in [policy.md](policy.md)) decides what a model call may do. Every check runs before
anything is sent; a refused call exits 2 and names the mode (except under `blind audit`, where 2
means a leak: there a refused call exits 3, "the audit could not run"). There is no fallback to another mode
or backend.

| Mode | Model calls | What is sent |
|---|---|---|
| `local-only` (default) | Loopback endpoints only (127.0.0.0/8, `::1`, `localhost`). `claude-cli`, the hosted Anthropic API and any other host are refused with "privacy.mode is local-only", and so is any call while `HTTP_PROXY`, `HTTPS_PROXY` or `ALL_PROXY` (either case) is set and every set `NO_PROXY`/`no_proxy` does not name the host (`*`, the host, or `host:port`), since fetch would send the loopback request through the proxy. | The caller's data, every string at most 120 characters. The policy part is the classes, the description in pieces, the `examples` and the `[keep] terms`. |
| `profile-only` | Remote endpoints allowed, over https (a loopback server may still use http). | Exactly the profile and the policy, with no value in the profile and every name a token (below). The policy part is the sensitive classes, the description split into pieces of at most 120 characters, and the `examples`, as you wrote them; `keep` goes as an empty list. Anything else (a non-empty `keep` included) is refused, and so is a description or example that holds a map value or spec entity form unless `--send-policy-anyway` (or `BLIND_SEND_POLICY_ANYWAY=1`) is given ([policy.md](policy.md#what-is-sent)). |
| `none` | None. `blind plan` uses the heuristic analyst; `blind audit` runs its mechanical and semantic layers only. | Nothing. |

`blind audit`'s model layer sends, under `local-only`, the blinded output's text as lines of at
most 120 characters, and under `profile-only` only the output's profile (see "How `blind audit`
checks the output").

**No value under `profile-only`.** `profile-only` is the mode in which a model never sees a value
(AGT-1832): it gets the profile's structure and statistics and the policy, nothing from a cell, a
line or a name. So:

- `[profile] samples` must be 0 or unset; `blind.toml` with `samples` above 0 under `profile-only`
  is an error, and `blind init` does not ask for it in that mode.
- `blind profile` and `blind plan` leave out every `samples`, `sampleSentences` and `sampleLines`
  entry, every document `outline` (a file's first line and its headings) and every transcript
  `speakers` list, and set `sampleCount` to 0, whatever `k` the profile was built with (`blind
  profile --samples N`). The documents, transcripts, columns and keys are still listed with
  their statistics, so the profile shape does not change between modes, and a note says what was
  left out. `.blind/profile.json` is saved the same way.
- A `profile-only` call whose profile has a `sampleCount` above 0, or any sample, sample sentence,
  sample line, outline entry or speaker (for example a profile built under `local-only`), is
  refused before anything is sent. Under `local-only` all of these are kept and sent as before.
- `[keep] terms` are not sent (AGT-1996). They are real values by design (a person's name found
  in prose, a kept speaker tag, an IP address or range, a vendor domain), so the policy goes with
  an empty `keep` list, and a payload whose `keep` is not empty is refused. Keep terms still work
  exactly as in the other modes, applied on this machine after the reply is mapped back: a header
  equal to one is kept by `blind plan` ahead of the analyst, an analyst entity whose canonical
  form is one is dropped (and an alias or part equal to one is taken out), and a model audit
  candidate quoting one is dropped. The `description` and `examples` are sent as written: write
  them with invented values, never real ones.

**Names under `profile-only`.** File and folder names, sheet names, headers and JSON keys are
document text too ("Avery Quill review.md", a sheet named after a client, an object keyed by
people's names, a headerless CSV whose first row of names was taken as the header, a header that
is itself a value). Under `profile-only` every model call replaces every one of them with an opaque
local token, and the reply is mapped back to the real locations on this machine before it is
checked and saved. `.blind/profile.json` and `.blind/spec.json` keep the real names; the tokens
exist only in memory for the one call.

| Profile string | Token |
|---|---|
| File path | every folder `dir_N`, the file `file_N`: `dir_1/dir_2/file_3` |
| Sheet name | `sheet_N` |
| Table header | `col_N`, its 1-based column in its table, for every header (`Status` and `Species` too) |
| JSON key segment | `["key_N"]` for every `.name` and `["..."]` segment: `$.visits[*].weight` goes as `$["key_2"][*]["key_1"]`; `[*]`, `.*` and `.*~` segments stay |

`N` counts from 1 over the distinct real strings in code-unit sorted order (headers: column
order), so the same profile always gives the same tokens. A token is a counter, never a hash or
anything derived from the salt, so it says nothing about the name it stands for. Keys and headers
are tokenised rather than left out, so the analyst still classifies their values from their
statistics. Tokens in a question's text (`file_N`, `dir_N`, `sheet_N`, `key_N`) are replaced by the
real names, JSON-quoted. A reply that names a location that was not sent is rejected whole. A
`profile-only` call whose profile carries a path, sheet name, header or key segment that is not a
token (or a `col_N` in another column) is refused before anything is sent. `blind profile` and
`blind plan` print a note with how many of each are tokenised.

**Column rules under `profile-only`.** With no value and no name to read, the analyst classifies
each column and key from its statistics and the policy; the system prompt tells it so and to ask
when the statistics cannot decide. Its column rules come back as `col_N` and `["key_N"]`, are
mapped to the real headers and keys, and are saved with `source: "analyst"` like any other. The
`[[columns]]` rules in `blind.toml` ([policy.md](policy.md#columns)) are applied after it, locally,
exactly as in the other modes, and win (`source: "policy"`). This is the recommended setup when a
hosted model must help: state what you know in `[[columns]]`, and let the model propose the rest
without seeing a value.

Each call prints one line to stderr before it is sent, after the command's name:
`blind plan: analyst · openai-compatible · m · local-only · 31570 bytes sent`. The line is
`role · backend · model · mode · [samples k ·] N bytes sent`, where `N` is the size of the request
and `samples k` is the profile's `sampleCount` (always 0), shown under `profile-only`. Under `profile-only`
the line is printed even when the command is quiet (`--quiet`). A call to a host that is not
loopback is also preceded, even with `--quiet`, by the host and the API key variable it sends.
