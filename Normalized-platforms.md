## Motivation

- Forward compatibility
- Handle product-specific quirks on product level
- Future-proof against cases like [IXUS 185](https://chdk.setepontos.com/index.php?topic=13837.msg141175#msg141175)

## Quirks

### Common

- EOS D30 & PowerShot D30 - Discard former
- IXUS 300 & IXUS 300HS - Discard former (modelId < 0x154000)
- IXUS 500 & IXUS 500HS - Discard former (modelId < 0x154000)

### CHDK

- `n_facebook` -> `nfacebook`
- `ixusw` -> `ixuswireless`

### ML

- `5dc` -> `5d`
- `eosm` -> `m`

## Remaining issues

- EOS M6 Mark II - `m6_2`?
