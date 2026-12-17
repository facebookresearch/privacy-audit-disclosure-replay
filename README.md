# Reference disclosure in privacy audits

This reader recounts how a frozen set of papers reported their reference models. It starts with grouped coding outcomes and compares all 11 derived counts to a separately pinned claim ledger. It does not re-code papers, train or query models, extract membership, or reproduce any benchmark or experiment.

## Run

On Linux with CPython 3.12, use a clean extraction with regular `0644` files and `0755` workflow directories. No packages or network access are required. Set `READER_PIN` to the SHA-256 of `TREE.json` from an independent review record.

```sh
python3.12 -I -B replay.py verify --manifest-sha256 "$READER_PIN"
python3.12 -I -B replay.py replay --manifest-sha256 "$READER_PIN"
PYTHONNOUSERSITE=1 python3.12 -B -m unittest -v test_replay
python3.12 -I -B replay.py verify --manifest-sha256 "$READER_PIN"
```

A successful replay prints JSON with its counts; malformed files or a different comparison result exit nonzero. The checkout workflow pins its own manifest, not a separate review's version.

`observations.json` groups papers by whether a reference-based result is reported, whether the reference was trained, the recorded non-member disclosure, whether training data was described, and whether the paper used an in/out design. Each row ends in a positive multiplicity. `reference.json` is the comparison only. There are 35 coded papers, 24 with a reference result, and 15 with a trained reference. Subtype counts use those 15 unless stated otherwise. Four report an in/out design; two of those four also state overlap. The 11 unresolved reports are seven ambiguous and four unstated, not evidence of overlap. Describing data is not the same as establishing disjointness.

The recorded codes still await human validation. No paper IDs, quotations, survey results, training or evaluation records, or operational audit methods are included. This is an unpublished review snapshot, not a public release or an
anonymous reviewer download. Distribution remains a separate decision.

## License

The reader code uses the MIT license in [LICENSE](LICENSE). This does not
change the scope of the reader or license the original study materials.
