# BLOCKED: IPX0004034000 (PXD031184) — digestion enzyme not stated

No SDRF is provided. The CK vs V design is clear, but the required protease is absent.

## What the deposit contains

- 6 raw files `SL-CK1..3.raw` and `SL-V1..3.raw` on an Orbitrap Fusion Lumos.
- Protocol: Arabidopsis leaf FASP, lectin enrichment (ConA/WGA/RCA120), N-glycoproteomics; MaxQuant 2.0.5.0 with Asn deamidation variable.
- No trypsin/protease statement, no reduction/alkylation reagents, no search tolerances.

## Why no SDRF

`comment[cleavage agent details]` is required and cannot be `not available`; the FASP description does not name the protease. A valid SDRF cannot be built without it.

## Unblock

The digestion enzyme and search settings for the N-glycoproteomics runs.
