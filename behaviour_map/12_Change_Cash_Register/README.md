# 12 Change Cash Register

Status: **CLOSED** (parent / open-level)  
Toolbar MSAA tile: **Change Cash Register**  
Primary window: **Change Cash Register**  
Date: 2026-12-12  
Verified: live HDPOSsmartV2.SA.exe via tools/hdpos-audit/behaviour_one.ps1  
Screenshots / raw: `screenshots/` · probes: `probes.txt`

## Probes (verbatim log)

```
TILE_STATE|Disabled=False|Cx=177|Cy=23
OPENED|Change Cash Register
SKIP_DESTRUCTIVE|OK
CLICK|...|OPENS|Manage Cash Register|MSG|Total Records : 2
EXIT|Cancel|NOW|HDPOS Smart V2
FINAL|HDPOS Smart V2
```

## Open inventory (if captured)

```
WINDOW=Change Cash Register
CTRL|Window.8||en=en|L=877|T=592|W=291|H=36|
CTRL|BUTTON|push|en=en|L=1087|T=598|W=75|H=23|Cancel
CTRL|BUTTON|push|en=en|L=1007|T=598|W=75|H=23|OK
CTRL|Window.8||en=en|L=877|T=445|W=291|H=183|
CTRL|Window.8||en=en|L=880|T=512|W=283|H=74|
CTRL|EDIT||en=DIS|L=880|T=512|W=283|H=74|Site#167, Hyper Drive lane  Sobha Apartment Road, Sarjapur ORR, Bellandur  Karnataka  Bangalore  
CTRL|Window.8||en=en|L=880|T=486|W=283|H=23|
CTRL|EDIT||en=en|L=880|T=486|W=257|H=20|01 - Manager's Drawer
CTRL|Window.8||en=en|L=1137|T=486|W=26|H=23|
CTRL|BUTTON|push|en=en|L=1137|T=486|W=26|H=20|...
CTRL|Window.8||en=DIS|L=880|T=459|W=283|H=23|
CTRL|EDIT||en=DIS|L=880|T=459|W=257|H=20|Hyper Drive Grocery Store
CTRL|Window.8||en=DIS|L=1137|T=459|W=26|H=23|
CTRL|BUTTON|push|en=DIS|L=1137|T=459|W=26|H=20|...
CTRL|Window.8||en=en|L=751|T=445|W=126|H=183|
CTRL|STATIC||en=en|L=820|T=513|W=51|H=13|Address :
CTRL|STATIC||en=en|L=784|T=461|W=87|H=13|Select Location :
CTRL|STATIC||en=en|L=759|T=488|W=112|H=13|Select Cash Register :
```

## Summary (verified)

| Control | Behaviour |
|---|---|
| Select Location + `...` | Disabled (locked to current location) |
| Select Cash Register + `...` | Opens **Manage Cash Register** (Total Records : 2) |
| Address | Read-only multiline |
| OK | **Not clicked** (would change register) |
| Cancel | Returns to main (no Confirm) |

## Notes

- Prefer this over shallow button_audit when they conflict.
- With invoice in progress: not re-tested this pass (E-004 warned Change Register may block).
