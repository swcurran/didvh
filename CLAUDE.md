# CLAUDE.md — did:vh DID Method (DIF)

## About This Repository

This repo holds the `did:vh` DID Method specification, hosted by the Decentralized
Identity Foundation (`decentralized-identity/didvh`).

A `did:vh` DID is just `did:vh:<SCID>`: no location component, so the DID Log can be
sourced from anywhere (the context the DID was received in, a watcher, a peer, a web
location) and verified the same way.

Local, machine-specific notes (clone paths, remotes) belong in `CLAUDE.local.md`, which
is git-ignored. Keep this file relevant to anyone working on the DIF repo.

**Current state:** `spec/` (standalone did:vh, v0.1 Editors Draft, `method` value
`did:vh:1.0`) is written, reviewed, and renders to `next/`; the watcher API is in
`watcherOpenAPI/`. Open PRs, stacked in this order: #13 `standalone` (key authorization
by `nextKeyHashes` only), then #16 `add-pqc` (ML-DSA cryptosuites), #15 `heartbeat`, and
#17 `no-state` (on `heartbeat`; `state` optional after the first entry). Each mirrors a
did:webvh v2.0 PR (#316, #319, #318, #320).

## Related Specifications

This repo has one spec, `spec/`. Two others define the same rules and have to be kept
in step with it:

| Spec | Repo | Relationship |
| ---- | ---- | ------------ |
| did:webvh | [`decentralized-identity/didwebvh`](https://github.com/decentralized-identity/didwebvh) `spec/` (v2.0 Editors Draft) | `spec/` is derived from it, with the "web" aspect removed. Shared material (log entries, SCID, entry hashes, key authorization, proofs, witnesses, watchers, security considerations) uses the same wording and the same RFC 2119 keywords. |
| VH Log | [`decentralized-identity/vhlog`](https://github.com/decentralized-identity/vhlog) `spec/` | The generalised log that did:webvh and did:vh are expected to become extensions of. VH Log uses its own terms (Log Controller, Log Verifier, `state` object, `specVersion`, extension). |
| did:vh on VH Log | `vhlog` repo, `examples/didvh/` | The same DID method written as a short VH Log extension that defines only the DID-specific parts. A `did:vh` DID, its DID Log and the result of resolving it have to be the same under `spec/` and `examples/didvh/`. |

When changing shared rules in `spec/`, make the matching change in did:webvh v2.0 and
VH Log, and check whether `examples/didvh/` restates the rule. Point out any place where
the specs have to differ.

### `spec/` — did:webvh minus "web"

Derived from did:webvh's `spec/` (all eight files). Removed or replaced everything that
exists because the DID contains a web location:

- Method-specific identifier: `did:vh:<SCID>` only — drop the domain/port/path parts,
  "Case Sensitivity and Normalization", and "International Domain Names".
- "The DID to HTTPS Transformation" as the *way to locate* the log — replaced by
  resolution options that pass the log directly or by reference (`srcLog` /
  `srcWitness`; `src` is a DID URL parameter only), and a non-normative "Sourcing the
  DID Log" section (see Design Decisions). A web location remains one way to obtain the
  log.
- "DID Portability" and the `portable` parameter (nothing to port — no location).
- "Publishing a Parallel `did:web` DID" and "Parallel `did:web` DID URL Path Handling".
- DID URL path handling, the `#files` / `#whois` services and the `/whois` use case
  (left to the DID Controller; not mentioned in the spec).
- `method` parameter values become `did:vh:<version>`; file names stay `did.jsonl` /
  `did-witness.json`.
- did:webvh's v1.0 history and upgrade rules: did:vh has no earlier version, so it
  mentions `updateKeys` only when comparing itself with did:webvh v1.0.
- Security/privacy considerations tied to DNS, domains, or HTTPS hosting (rewrite for
  location-independent sourcing; keep transport rules that apply to web locations).

Everything else from did:webvh (log entry structure, SCID, entry hashing, parameters,
key authorization, witnesses, watchers, cryptographic agility) is kept inline, adjusted
for `did:vh`. The DID-specific sections (resolution options, `src`, sourcing,
peer-to-peer updates, error names) come from the pre-DIF did:vh draft.

VH Log behaviour that did:webvh lacks is written out inline in `spec/`, so that `spec/`
stays equivalent to VH Log: whole-second `versionTime`; the deactivating entry is the
last entry; controllers distribute only extending logs; witnesses approve at most one
child of an entry; no conflicting proofs in the witness file; "Results of Processing the
Log"; "Comparing Copies of a DID Log" (`checkWatchers`/`extraWatchers`/`minCopies`,
`copies`/`warnings`); "Selecting a Version"; "Forked Logs"; and "Publishing and
Retrieving DID Log Resources" (transport/SSRF rules, moved out of the now non-normative
Security Considerations).

Neither spec defines DID URL path handling or `#files`/`#whois` services. The watcher
notification uses did:webvh's `POST /log?did=` (matching the did:webvh watcher OpenAPI),
where VH Log uses `?id=` — an open `::: issue` in VH Log ("Name of the identifier query
parameter").

The watcher API is defined in `watcherOpenAPI/watcher-v1.0.0.yml`, derived from
did:webvh's file of the same name and adapted for did:vh (`POST /log` with a `src` DID URL
or the log as the body; `POST /witness`; the witness file as an array). Keep it in step
with "Watcher HTTP API Operations" in `spec/specification.md`.

## Repo Setup

Tooling (Spec-Up 0.11.6, `render.mjs`/`edit.mjs`/`spec-refs.mjs`, `.npmrc`, the
`main`-branch render workflow, `LICENSE.md`) came from the pre-DIF did:vh repo.
`.gitignore` must keep `CLAUDE.local.md` and `.claude/settings.local.json` ignored.
`specs.json` has one spec (`./spec`, output `./next`); `index.html` redirects to it.

## Notes for Claude

- **Spec-Up:** v0.11.6 from npm. Add external references to `spec_refs` in `specs.json`
  (made available to `[[spec:name]]` by `spec-refs.mjs`). Do NOT use `external_specs`:
  in 0.11.6 it only fetches other Spec-Up pages for `[[xref:]]` terms, and fetching
  non-Spec-Up pages produces huge jsdom CSS error dumps.
- **Don't split `[[ref: ...]]` / `[[spec: ...]]` across lines** — Spec-Up resolves only
  the first line's text (e.g. `[[ref: log` + newline + `entries]]` becomes "log").
- **Rendered output** folders are git-ignored: don't edit or commit them.
- **Check after edits:** `npm run render`, and confirm every `href="#..."` in the
  rendered `next/index.html` has a matching `id`. Spec-Up derives anchors from heading
  text, so a renamed heading breaks inbound links — check the links into this repo from
  did:webvh, VH Log and `examples/didvh/` before renaming.

## Design Decisions (open to revision)

Some come from the pre-DIF draft; the rest were decided in the review of `spec/`
(November–December 2026).

- DID is `did:vh:<SCID>` only; the spec version is in the `method` parameter
  (`did:vh:1.0`), not the DID.
- Log/witness file names `did.jsonl` / `did-witness.json`, as in did:webvh.
- **Resolve vs. source are separated.** Read (Resolve) is normative: `resolve(did,
  resolutionOptions)` with exactly one DID Log per call. The log and the witness file are
  each passed directly (`didLog` JSONL / `didWitness`) or by reference (`srcLog` /
  `srcWitness`: the URL of the file itself — https, or loopback http, possibly with a
  query; a local `file:` file; or another supported scheme — retrieved as given, no path
  appended), independently, so they can be mixed. `srcWitness` is fetched only when
  witnesses are required; missing = no proofs. Plus
  `versionId`/`versionTime`/`versionNumber`. The resolver does not discover logs itself;
  it compares extra copies only when asked (`checkWatchers` / `extraWatchers` /
  `minCopies`). "Sourcing the DID Log" is a separate, non-normative section.
- `includeDidLog` (did:vh only, not in VH Log for now) returns the verified reference
  copy (to its last valid entry, not cut to a target version) and witness file as
  `didLog` / `didWitness` in didResolutionMetadata, in the same form as the input
  options; nothing on error.
- `src` is a **DID URL parameter only** (did:scid-compatible base location). The
  dereferencer derives `srcLog`/`srcWitness` by appending `/did.jsonl` and
  `/did-witness.json` — no `.well-known` (dropped: the DID isn't the domain's, and
  did:scid doesn't use it), for every scheme and an empty path; the
  `did.jsonl`/`did-witness.json` names are required only there.
- `file:` and loopback-http `srcLog`/`srcWitness` only for resolvers local to their client;
  network-facing resolvers reject them (`invalidOptions`); a `src` DID URL parameter must be
  https or another hierarchical scheme, never `file:`/`http` (`invalidDidUrl` otherwise).
  Only `src` and the version parameters can be DID URL parameters.
- Peer-to-peer updates send only new entries (plus `did-witness.json` when needed); the
  normative rule lives in Update (Rotate) → Applying Peer-to-Peer Updates.
- No `portable` parameter, no parallel did:web, and no DID URL path handling or
  `#files`/`#whois` services — those are left to the DID Controller and not mentioned.
- **Key authorization** (same as did:webvh v2.0 and VH Log). No `updateKeys`.
  - The keys that sign the first entry are bound into the SCID. The `versionId` input to
    the SCID hash is the *signing key string*: the multikeys of all first-entry proof
    keys, sorted by code point, joined with single spaces. The first entry has exactly
    one proof per bound key, all valid.
  - `nextKeyHashes` is required in the first entry and carries forward when a later entry
    omits it. A key whose hash is in the active list can sign any number of entries.
  - A *used key* is one that has signed an entry. Its hash can never be listed in a later
    `nextKeyHashes`, including the one in the entry it signs. Extra values in the list
    are hashes of other keys or of random values, and each must be a valid hash.
  - `nextKeyHashes: []` stops updates (in did:webvh v1.0 it turned the commitment off).
    Its meaning, and deactivation, are open in did:webvh issue #330.
  - An entry without a post-quantum proof SHOULD set a new list.
- **Proofs.** `proof` MUST be an array, even with one proof. Data Integrity allows a
  single object as well, so this narrows DI without contradicting it. An entry can have
  several proofs, each from a distinct authorized key, and every signing key becomes
  used. `verificationMethod` is exactly the did:key verification method for the key
  type: `did:key:<mk>#<mk>` for Ed25519, and `did:key:<mk>#vm` for ML-DSA (did:key PR
  #78). Witness `id`s are key hashes, calculated as for `nextKeyHashes`. The
  `verificationHash` short form was removed in December 2026: an implementer measured
  under 1% savings once the log is gzipped.
- **Post-quantum** (#16 `add-pqc`): `mldsa44-jcs-2024` and `mldsa65-jcs-2024`, with
  `mldsa87-jcs-2024` listed as pending (MUST NOT use, MUST reject) until W3C
  vc-di-quantum-resistant defines it. Once an entry has a post-quantum proof, every later
  entry needs one. Don't say "hybrid": say "more than one proof" or "proof set".
- **Terminology**: the audience is general developers, not KERI developers. State the
  mechanism plainly ("commits to the hashes of the keys that can sign later entries").
  Use "key pre-rotation" only in its definition, the abstract, the post-quantum security
  text, and the Next Key Hash section intro.
- Error names follow did:webvh's camelCase style — still to be aligned with DID
  Resolution's current `INVALID_DID`-style names.

## Open TODOs

- Add a comparison with did:cel (<https://w3c-ccg.github.io/did-cel-spec/>), e.g. a
  "Related DID Methods" overview section covering did:scid and did:cel.
- Explore `src` naming a DID method that stores the log (as did:scid allows), and other
  storage options (DID-Linked Resources, content-addressed storage, registries).
- Review the error names and the `copies`/`warnings` placement in didResolutionMetadata.
- **Before finalizing did:webvh v2.0 and did:vh v1.0** (deferred while those specs are
  changing a lot; already made in VH Log, December 2026). Apply to both specs:
  - Processing the DID Log: move "verify the SCID" for the first entry from step 5 to step
    3, ahead of the `versionId` and `versionTime` checks. The first entry's hash is
    calculated from the SCID, and the proof check in step 2 relies on the keys bound into
    it. Editorial only, no change in requirements. Update any references to the step
    numbers, such as "entry hash verification (step 3)", which becomes step 4.
  - Comparing Copies of a DID Log (did:vh `spec/`; did:webvh has no such section yet, so
    apply it when the section is added): a copy is now trusted only if its common entries
    (the first `k`, `k` the length of the shorter) are byte-identical to the fully verified
    reference copy; otherwise it is verified in full, and is the same log if its common
    `versionId` values all match, or a fork if not. The old check of a single `versionId`
    let a copy with arbitrary earlier lines count as `current`/`behind` (and towards
    `minCopies`), and let a longer copy's unverified lines become the reference copy (and
    be returned by `includeDidLog`). Also replace the "These checks rely on two
    properties" paragraph. Take the text from VH Log, "Comparing Copies of a Log".
  - JSON Lines (did:webvh issue #312, and the same gap in did:vh): the specs rely on
    jsonlines.org and give only a one-line summary ("remove whitespace, append `\n`"), with
    nothing on how a resolver reads the file. Keep JSON Lines as the format and reference
    jsonlines.org informatively, but state the processing inline because JSON Lines has no
    formal standard: UTF-8 without a BOM; one JSON object per line, no whitespace between
    tokens; every line ends with LF; read by splitting at LF (a final line without LF is
    read, CR before LF is allowed); line `k` is entry `k`; a line that is not a JSON object
    (blank, BOM, invalid UTF-8, duplicate member names) fails verification; SHOULD write
    each entry in JCS form so copies are byte-identical; note that RFC 7464 is a different
    format. Take the text from VH Log, "Log File Format" (under "The VH Log File"). Also
    covers did:vh's `didLog` string.

## Authoring Guidelines

- Normative requirements use RFC 2119 terms (MUST, SHOULD, MAY); each normative
  statement should be individually testable.
- Security and Privacy Considerations sections are **non-normative** (following DID Core
  §9/§10): put every RFC 2119 requirement in the normative body and have the
  considerations sections describe threats and link to it.
- Wording: say "pass directly" / "pass by reference" (not "conveyance"); "web location"
  only for https / loopback-http `srcLog`/`srcWitness` references and https `src` values.
- Lowercase must/should/may: use an RFC 2119 keyword if the sentence states a
  requirement; otherwise reword ("can", "needs to", "has to"). "may" meaning "might" is
  fine.
- Entry-level checks say "MUST cause the entry to fail verification" (not "reject" or
  "terminate resolution"); the outcome is defined once, in "Results of Processing the
  Log".
- Keep `spec/` self-contained: state shared rules inline rather than referring to
  did:webvh or VH Log.
