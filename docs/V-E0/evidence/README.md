# V-E0 image evidence assets

This directory holds the original image binaries and their integrity manifest.

## Required folder layout

- `original-hardware-photos/` — 43 original hardware/document photographs.
- `generated-engineering-artwork/` — 9 generated/conceptual engineering images.
- `IMAGE_MANIFEST.csv` — source filename, classification, dimensions where readable, byte size, and SHA-256.

The files are supplied in the prepared archive `V-E0_GitHub_Evidence_Upload.zip`. Extract the archive at the repository root, preserving the `docs/V-E0/evidence/` paths.

Original photographs should remain byte-for-byte unchanged. Keep generated artwork separate and label it conceptual. Do not treat generated wiring diagrams or trace maps as verified electrical documentation.

The V-E0 gallery in `turnflockoff/WEBSITE-TURNFLOCKOFF` loads the originals from these repository paths. The gallery will show a missing-file placeholder until the corresponding image binaries are committed here.
