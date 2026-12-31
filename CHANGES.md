# Changes

Design changes to the drafts and YANG modules, newest first. Each entry
says what changed and why. Editorial fixes are left to the git history.

Entry format:

```
## YYYY-MM-DD Short title
- Documents: collection | capabilities | streaming
- Change:
- Reason:
- Open: (if anything is left for later)
```

## 2026-11-03 Rename the core drafts and the capabilities module
- Documents: all
- Change: `draft-yoon-ippm-collection-measure` became
  `draft-yoon-bpm-pm-collection`, and
  `draft-yoon-ippm-collection-interval-capabilities` became
  `draft-yoon-bpm-pm-capabilities`. Module `ietf-pm-interval-capabilities`
  became `ietf-pm-capabilities`.
- Reason: The draft names now match their modules, so working group
  adoption changes only the prefix. The capabilities module advertises
  measurement methods and collection types as well as intervals.

## 2026-10-30 Remove dependencies from the core documents
- Documents: all
- Change: The collection draft no longer refers to the capabilities and
  streaming drafts. Measurement method metadata and collection interval
  data validity were updated.
- Reason: The core documents must be usable by any technology-specific
  document.

## 2026-10-29 Cite G.7710 without clause numbers
- Documents: collection, streaming
- Change: Clause numbers were removed from references to ITU-T G.7710.
  The transport profile text was revised, and the maintenance profiles
  now list counts only.
- Reason: Not recorded.

## 2026-10-23 Defer the interval boundary rules
- Documents: all
- Change: The rules on integer multiples, phase alignment and variable
  sampling were taken out. The range `1..max` and the uniform-time
  offset were kept.
- Reason: Not recorded.
- Open: Revisit in the working group -01 version.

## 2026-10-22 Restructure all three documents
- Documents: all
- Change: The base identity `performance-parameter` moved from
  `ietf-pm-parameters` to `ietf-pm-collection`, and parameters are now
  identified by identities instead of strings. Each collection type
  became a presence container. The capabilities module now also
  advertises the supported collection types. In `ietf-pm-parameters`,
  the parameter containers were replaced by one feature per transport
  profile. The module prefixes changed to `pm-co`, `pm-ic` and `pm-pa`.
- Reason: Not recorded.

## 2026-08-23 Replace the current and recent registers
- Documents: collection, capabilities
- Change: The text on current and recent registers was replaced by
  current and retained intervals. `retained-interval-count` was added
  to the capabilities module.
- Reason: A server is not required to retain completed intervals. If it
  does, a client needs to know how many it can read back and how long a
  reporting period can be.

## 2026-08-22 Add the interval end time
- Documents: collection
- Change: `interval-end-time` was added, with the suspect reasons
  `outage` and `measurement-boundary`.
- Reason: The end time is the authoritative measurement time for
  correlation; the notification eventTime only shows when the
  notification was generated. The new reasons cover cases in which ITU-T
  G.7710 sets the suspect interval flag.

## 2026-07-06 Split one draft into three
- Documents: all
- Change: The collection model and the interval capabilities were moved
  out of `draft-yoon-ccamp-pm-streaming` into their own drafts.
- Reason: The generic collection model can be reused independently of
  any transport technology.
