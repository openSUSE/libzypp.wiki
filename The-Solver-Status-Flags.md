How to Read the Solver Flags
============================

The solver logs status tags like `U_Th_` or `U_Lu_`, this table describes the
flags in the order of appearance.

| Tags           | Meaning         | Description|
| :------------- | :-------------  | :------------ |
| [IU]   | **I**nstalled, **U**ninstalled  | Status of the item |
| [BSN_] | **B**roken, **S**atisfied, **N**ot relevant, **_** = not a patch      | Patch status|
| [TL_]  | **T**ransacts, **L**ocked, **_** = stays unchanged | Transaction status |
| [slhu] | **s**o**l**ver, **h** = application logic (YaST, zypper), explicitly by **u**ser | Who set the status |
| [OU_]  | Removed due to **O**bsoletes or installs as **U**pdate | Update status |
| [rsou] | The item is **r**ecommended, **s**uggested, **o**rphaned, **u**nneeded | Dependency type |

A transaction means the item is changed from uninstalled to installed, or the
other way round, from installed to uninstalled.

E.g. `U_Th_` means the item is uninstalled and is selected to install by the
application logic.
