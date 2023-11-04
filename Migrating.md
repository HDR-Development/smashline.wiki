# Migrating from smashline to smashline-2

(For reference, this repository is for smashline-2)

As a measure of comparison, let's list the features from smashline-1 to smashline-2:

Guide:
- :white_check_mark: - Integrated
- :x: - Removed/Doesn't Exist
- :paperclip: - Planned

| Feature Name | Smashline 1 | Smashline 2 |
|-|-|-|
| Plugin Hot Reloading | :white_check_mark: | :paperclip: |
| ACMD Asset Format | :x: | :white_check_mark: |
| ACMD Function Replacements | :white_check_mark: | :white_check_mark: |
| Status Function Replacements | :white_check_mark: | :white_check_mark: |
| [OPFF Code](## "Once per fighter frame") | :white_check_mark: | :white_check_mark: |
| Init/Reset Callbacks | :white_check_mark: | :white_check_mark: |
| ACMD Language Macro | :white_check_mark: | :x: |
| Adding ACMD to weapons without it | :x: | :white_check_mark: |
| Adding Status to weapons without it | :x: | :white_check_mark: |
| `call_original` in ACMD/Status | :white_check_mark: | :x: |
| Article/Weapon Cloning | :x: | :white_check_mark: |
| Adding new param objects to `vl.prc` | :x: | :white_check_mark: |
| Transplanting effects between fighters | :x: | :white_check_mark: |
| Symbol Hooks | :white_check_mark: | :x: (was poorly supported anyways) |