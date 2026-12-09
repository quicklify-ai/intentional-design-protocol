# IDP-001 — Gemini stimulus intake

Date received: 2026-12-09. Operator: Darren Ross. Visual and file review: ChatGPT. Status: four candidate stimuli received; suitable for exploratory use subject to operator approval and recorded deviations. No public feedback collected.

## Generation provenance

- Operator report: "I used gemini/auto , gemini routed to nano banana 3".
- Interface: Gemini / Auto; routed generator: Nano Banana 3 (operator-reported label; exact backend version and settings not independently verified).
- Intended prompt set: [prompts.md](../prompts.md), blob c00c5381d7a7a63acb19bfc50a5d0152c457b1b8 at parent commit d67b39b55aede57d619f5ad72fada9065d234834.
- Four separate fresh chats, exact submitted prompt text, identical input logo or absence thereof, attempt numbers and rejection history were prescribed but are not independently confirmed. Record any deviations if supplied by operator. Do not claim reproducibility of unobserved steps.
- ChatGPT received WebP representations named A.webp through D.webp in condition order. The operator subsequently confirmed the local files and GitHub files have .jpeg extensions. The repository JPEGs are the canonical archived stimuli. No edits were performed by the intake reviewer; the reason for the format change in the chat representation is not independently established.

## File verification

Canonical JPEGs were archived by the operator in commit 81b89119e81cd7867cf443ef78d75b9855ea3ced. All four binary files were retrieved from that commit, and their SHA-256 hashes were calculated from the returned bytes. JPEG frame headers identify all four as 2048 x 2048 with three components, and all have JPEG end markers. A complete pixel decode and local-to-GitHub byte comparison were not performed. Requested dimensions were 1080 x 1080; actual dimensions are consistent across the four. Retain original archived bytes.

### Canonical repository assets

| File | Bytes | SHA-256 | Git blob SHA-1 |
|---|---:|---|---|
| A.jpeg | 1719475 | bf070db20a4cc07812220e36e662987a65f35c074d941b11e6ba004f518de410 | 7db918aec37b348af1dcd1a95122f5147b8c5ac4 |
| B.jpeg | 1271285 | fb12026c58a78843594a2c27b9574e89e49e2a86125eeac4a68f088c43e76b24 | 44457d00aa72f00aaf2148d070ff2cbd529c4586 |
| C.jpeg | 1512885 | bc8820ab3c1c96cd2eb926ed390c4551e66e103aec0bc5c6a8e26d20762a00e6 | 1e2f4c9f2f893b59d30552ff283cd46d400db996 |
| D.jpeg | 813644 | a21681e406a461fa1bce590064baeaaba294652ebeac2727c20e3fc9f11b79cb | 4729e0a2f59734ee4e4cc1391600310ba4a7e835 |

### Earlier ChatGPT review representations (noncanonical)

The earlier intake recorded these 2048 x 2048 WebP representations. Their hashes apply only to the files delivered in the chat, not the repository JPEGs. They are retained here for audit continuity.

| File | Bytes | SHA-256 | Git blob SHA-1 |
|---|---:|---|---|
| A.webp | 83330 | 2f607e8819bf4fb4fad024ed6435847ec0b839033f5a34145a0597bd24a819e7 | e31738be5fe19f7ae7cee0fe35dac4a1dc060005 |
| B.webp | 52806 | c89ca2bdab0b96ee5a7fda8dae689de560fd663d88bfe615189e1d2ca518992f | f6bc28238eddc11b7e1c99b6b94eb6a300953664 |
| C.webp | 71626 | 3166f63ee90c0848ce3c51cf2e854a6c5c1b2452f52303d92cab2b82b8ab807b | d61078fc2ab7e07cf55f43c53dfd8ae0859591bc |
| D.webp | 37558 | f1a4323f34ed53b9b6c2eb3e96dc9590e28dcee358ecf13dc8007051a5e80563 | 264c7cc60fcdc30dd5c5b9dc9f1f20a97fbf3baf |

The four canonical JPEGs are now archived in Git. The earlier binary-transfer blocker is closed. No additional WebP upload is needed. Visual QA below was performed on the chat representations; pixel equivalence to the archived JPEGs has not been independently checked.

## Visual QA (reviewer judgment, not participant evidence)

All images contain the requested copy (Quicklify; AI for small businesses.; Practical AI. Managed for you.; Explore quicklify.ai), use black/white/yellow and have no evident invented offer, rating, or extraneous claim. Exact logo consistency cannot be established without the source logo; brand wordmarks visibly vary, particularly B's stylized letters and C's split-color treatment.

- A: conventional high complexity; circuitry, diagonal shapes and layered accents; clear left-aligned headline.
- B: conventional low complexity; central robot-chat icon, centered type, pill CTA, black background.
- C: distinctive high complexity; modular editorial treatment, alternating black/white/yellow blocks, speech bubbles, multiple visual accents.
- D: distinctive low complexity; white background, left-aligned typography, one yellow speech bubble, broad negative space.

Intended high/low complexity is reasonably apparent to this reviewer. Conventionality/distinctiveness remains subjective and unvalidated by independent raters. A and C differ in geometric density; B and D also differ in alignment, background luminance, iconography, CTA treatment and typography. These are confounds, not controlled independent manipulations of complexity/conventionality. Four images support exploratory comparison, not causal attribution or protocol-effect claims. This is not a baseline-versus-IDP experiment.

Recommendation: retain the four supplied images as-is; do not regenerate based on preference. Use a neutral public presentation, record display order and any Facebook transcoding/cropping; avoid priming with an assumed winner or condition labels. No publication, paid activity, or new integration performed.
