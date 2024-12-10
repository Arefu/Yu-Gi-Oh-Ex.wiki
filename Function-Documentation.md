These are the entry point for a function that I am certain of the purpose for, most of these are here because I have either my own detour in place to extend or remove behavior. They are provided as-is and I may be incorrect with their purpose.


| Address | Name | Description |
|---|---|---|
`0x1407F93E0`| GAME::Store::TakeCurrencyFromPlayer | a1 = The location of the struct containing the current Wallet / a2 = The amount to deduct by.

| Address | Name | Description |
|---|---|---|
`0x14005FD90` | _Not Named_ | Set's up the SP duel, checks to see if some values are set (Halves LP and limits Max number of cards)|


## Duel Setup Functions
The functions in this table in someway relate to setting up a duel. E.G. Setup Field, Set Duel Timer... Etc.

| Address | Name | Description
|---|---|---|
|`0x140769750`| YGO::DuelSetup:::Setup_DuelTimer | Set's the Duel Timer Timeout (_MP Only_).|