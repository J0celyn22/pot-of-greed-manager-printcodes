# pot-of-greed-printcodes

Manual print code files of [Pot of Greed Manager](https://github.com/J0celyn22/pot-of-greed-manager), used there as the
submodule `Database/printcode_manual/`.

One file per set and language, `<set>-<region>.json`, mapping a full print code to a Konami ID:

```json
{
  "CORI-FR095": 23310,
  "DL1-001": [1111, 2222],
  "CORI-FR096": null
}
```

A list names several cards under one print code (the card of the set files first). `null` means not filled in yet.
The numbers of the second line are placeholders.

Check every value before adding it: the application trusts these files over the downloaded set files.
