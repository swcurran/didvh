## `did:vh` Version Changelog

The following lists the substantive changes in each version of the
specification.

- Version 0.1 (Editors Draft)
  - Initial draft, derived from the `did:webvh` Editors Draft (beyond v1.0)
    with the domain and path removed from the DID: a `did:vh` DID is
    `did:vh:<SCID>`.
  - Defines resolution as the DID Resolution `resolve(did,
    resolutionOptions)` function, with `did:vh` resolution options for the two
    ways of passing the log and witness proofs file: directly (`didLog`,
    `didWitness`) or by reference (`srcLog`, `srcWitness`, each naming a
    file at an `https` web location, a location using another supported URL
    scheme such as `ipns`, or, for a local [[ref: Resolver]], a loopback
    `http` location or a local file), plus the version options
    (`versionId`, `versionTime`, `versionNumber`).
  - Defines the `src` DID URL query parameter, aligned with `did:scid`,
    naming the location of `did.jsonl` and `did-witness.json`, from which a
    dereferencer derives `srcLog` and `srcWitness` by appending the file
    names. No `/.well-known/` location is used.
  - Defines the result of processing a log in which an entry fails
    verification, and uses the `featureNotSupported` error for a `method`
    version the [[ref: Resolver]] does not support.
  - Changes key authorization. `updateKeys` is not used. The keys
    that sign the first entry are instead bound into the [[ref: SCID]]: the
    `versionId` input to the [[ref: SCID]] is their [[ref: multikeys]],
    sorted and separated by spaces, and the first entry has one proof from
    each of them. `nextKeyHashes` is required in the first entry and
    carries forward when a later entry omits it: every proof on a later
    entry is signed by a key whose hash is in the active `nextKeyHashes`,
    and such a key can sign any number of entries. Once a key has signed an
    entry, its hash cannot appear in a `nextKeyHashes` set afterwards, so
    setting a new list retires the keys that have signed. An entry with no
    post-quantum proof **SHOULD** set a new `nextKeyHashes`. An entry can
    have more than one proof, such as for hybrid signatures. Setting
    `nextKeyHashes` to `[]` stops further updates, where in `did:webvh` v1.0
    [[spec:didwebvh-v1.0]] it turns off the commitment to next keys.
  - Identifies the key that signed a proof by its [[ref: did:key]]
    verification method, exactly as the [[ref: did:key]] specification
    defines it for the key type, such as `did:key:<multikey>#vm` for
    ML-DSA keys, rather than repeating a large post-quantum key in the
    fragment. Each witness `id` is the hash of the witness's public key, calculated as for
    `nextKeyHashes`, not a `did:key` DID as in `did:webvh` v1.0
    [[spec:didwebvh-v1.0]]. See [Proof
    Verification Methods](#proof-verification-methods) and [The `witness`
    Parameter](#the-witness-parameter).
  - Returns `ttl` and the `witness` `threshold` as integers in the DID
    Document Metadata, as now permitted by DID Resolution.
  - Makes retaining a `versionId` from an earlier resolution optional for a
    [[ref: Resolver]], with a warning (not an error) for a copy shorter than
    the retained version.
  - Defines the `did:vh` [[ref: watcher]] HTTP API in its own OpenAPI
    definition, derived from that of `did:webvh`.
  - Adds the `includeDidLog` option, returning the verified log and witness
    proofs file in the resolution metadata (`didLog`, `didWitness`).
  - Adds optional comparison of the log with copies held by
    [[ref: watchers]] (`checkWatchers`, `extraWatchers`, `minCopies`), with
    the `logForked` and `insufficientCopies` errors and `copies` and
    `warnings` resolution metadata.
  - Describes, non-normatively, how a client sources the [[ref: DID Log]]
    (the log itself or a reference to it) before resolution — known in
    context, from [[ref: watchers]], peer-to-peer exchange (with updates sent
    as the complete log or just the new entries), and from a web location —
    and how to manage freshness and duplicity.
  - Removes the `did:webvh` features that depend on a web location: the
    DID-to-HTTPS transformation and domain-name rules, the `portable`
    parameter, and parallel `did:web` publishing.
  - Requires `versionTime` values in whole seconds; makes an entry that sets
    `deactivated` to `true` the last entry of the DID; requires
    [[ref: DID Controllers]] to distribute only logs that extend the log they
    previously distributed, and [[ref: witnesses]] to approve at most one
    entry with the same predecessor.
  - Adds the optional `heartbeat` [[ref: parameter]], an [[spec:ISO8601]]
    [duration](https://www.rfc-editor.org/rfc/rfc3339#appendix-A). Once set, it cannot be turned off or made longer, and the
    [[ref: DID Controller]] has to distribute a valid new [[ref: log entry]] with a
    `versionTime` within each heartbeat period. Otherwise the DID is deactivated as of the
    deadline that was missed, including when resolving from an out-of-date copy of
    the log, and [[ref: Resolvers]] **MUST NOT** serve cached results past
    it. Resolution metadata includes `heartbeat` and `heartbeatDeadline`. See [Heartbeat](#heartbeat).
  - Makes `state` optional in every [[ref: log entry]] after the first. When
    `state` is left out, the currently active [[ref: DIDDoc]] remains in effect. See [The DID Log File](#the-did-log-file) and [Read
    (Resolve)](#read-resolve).
  - Makes the Security and Privacy Considerations sections non-normative,
    moving the transport requirements into [Publishing and Retrieving DID Log
    Resources](#publishing-and-retrieving-did-log-resources), adds a [Forked
    Logs](#forked-logs) section, and drops the Resolver Validation
    Checklist.
