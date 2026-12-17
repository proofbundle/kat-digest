# kat-digest

Known-answer folders for 46 digest algorithms, generated on 24 September 2026 by `generator/generate_ground_truths_v2.py` (one machine path in that file is replaced with `<host path>`; the folders and their OpenTimestamps proofs are byte-identical to the originals).

## What is in the folders

23 folders have a Python-computed output in `ground-truths/ground_truth.json`; 23 hold `NOT_IMPLEMENTED`. 23 of the computed outputs can be rechecked from the folder alone. How the computed outputs were produced: input is the 29 bytes `test message for ground truth`; output from Python hashlib.

The JavaScript and Rust entries in the ground-truth files name a library; no JavaScript or Rust output was computed.

`vectors/standard/test_vectors.json` exists in 0 folders and holds 0 vectors in total; 0 of them have every hex field made of one repeated byte value (for example key `1414...14`, expected output `5a5a...5a`).

`INDEX.tsv` lists every folder with its counts; each folder has `STATUS.json` and `README.md`.

## Verify

`MANIFEST.tsv` lists SHA-256, SHA3-384 and BLAKE3 for every file, and `signatures/` holds the signatures and the commands in `signatures/README.md`.

ProofBundle
