# BLOCKED: IPX0011314000 (PXD061676) — no digestion or search protocol

No SDRF is provided. The APEX2/GFP comparison is clear, but no digestion or search parameters are deposited.

## What the deposit contains

- 4 raw files: `MSP2300763_Apex_1/2.raw` and `MSP2300763_GFP_1/2.raw` (U2OS cells, APEX2-rSFV vs GFP control), Orbitrap Exploris 480.
- Protocol: APEX2 proximity labelling with biotin-phenol/H2O2, quencher, streptavidin enrichment; LC-MS/MS at 30% NCE.
- No digestion enzyme, reduction/alkylation, modifications, tolerances or search engine are stated; no sample sheet beyond the Apex/GFP names.

## Why no SDRF

`comment[cleavage agent details]` is required and cannot be `not available`; neither protocol field names a protease. Modifications and search settings are also absent, so a valid SDRF cannot be built.

## Unblock

The proteomics sample-prep and search protocol (enzyme, modifications, tolerances, search engine) for the APEX2 and GFP samples.
