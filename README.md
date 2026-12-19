# AM1-BCC-ELF10 charges for the OpenFF Industry Benchmark Season 1 v1.1 set

Partial charges computed with `am1bccelf10` (OpenEye, through the OpenFF
Toolkit) for the 9,919 molecules of the set. 
The charges do not depend on the conformer.

## Format Example

```
{
  "dataset": ..., "version": ..., "method": ..., "unit": ..., "counts": {...}, ...,
  "molecules": {
    "bri-01356": {
      "entries": ["BRI-01356-00"],
      "smiles": "NC(=O)c1ccc(NC(=O)CN2CCC(NC(=O)O)CC2)cc1",
      "mapped_smiles": "[N:1]([C:2](=[O:3])[c:4]1...",
      "status": "ok",
      "charges": [-0.67772, 0.68177, -0.61193, ...]
    },
    ...
  }
}
```