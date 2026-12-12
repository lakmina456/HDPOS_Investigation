# 13 Sales Invoice

Status: **CLOSED** (parent / open-level)  
Toolbar MSAA tile: **Sales Invoice**  
Primary window: **Sales Invoice Manager**  
Date: 2026-12-12  
Verified: live HDPOSsmartV2.SA.exe via tools/hdpos-audit/behaviour_one.ps1  
Screenshots / raw: `screenshots/` · probes: `probes.txt`

## Probes (verbatim log)

```
TILE_STATE|Disabled=False|Cx=244|Cy=23
OPENED|Sales Invoice Manager
CLICK|Web Order|STAY|Sales Invoice Manager
CLICK|Not Delivered|STAY|Sales Invoice Manager
CLICK|Delivered|STAY|Sales Invoice Manager
CLICK|Pending|STAY|Sales Invoice Manager
CLICK|Cleared|STAY|Sales Invoice Manager
SKIP_DESTRUCTIVE|->
CLICK|!|OPENS|Advanced Search|MSG|( Any of the comma separated text may be present in the row ) || ( Search text MUST be present in ALL selected columns ) || ( Search text could be present in ANY of the selected columns ) || Comparison Operator : || Columns to Search : || Clear All || Select All
CLICK|Search|STAY|Sales Invoice Manager
CLICK|Apply Date|STAY|Sales Invoice Manager
CLICK||STAY|Sales Invoice Manager
TILE|View Invoice|OPENS|Information|MSG|Please Select Record to View
TILE|Cancel Invoice|OPENS|Information|MSG|Please Select Record to Cancel
TILE|Mark As Not Delivered|OPENS|Information|MSG|Please Select Record to Mark as Not Delivered.
EXCEPTION|Unhandled exception has occurred in your application. If you click Continue, the application will ignore this error and attempt to continue. If you click Quit, the application will close immediately.    Object reference not set to an instance of an object.
TILE|securedToolStripButton1|EXCEPTION_NRE_NO_SELECTION
EXCEPTION|Unhandled exception has occurred in your application. If you click Continue, the application will ignore this error and attempt to continue. If you click Quit, the application will close immediately.    Object reference not set to an instance of an object.
TILE|securedToolStripButton2|EXCEPTION_NRE_NO_SELECTION
TILE|Clone Invoice|OPENS|Information|MSG|Please Select Invoice to Clone
SKIP_TILE|Delete Invoice
TILE|Missing Sales Invoice Numbers|OPENS|Missing Sales Invoice Numbers|MSG|Prefix : || To : || From :
TILE|securedToolStripButton1|OPENS|Error|MSG|Please select invoice to export item.
TILE|Complete Export Item|OPENS|Error|MSG|Please select invoice to export item.
TILE|Receive Payment For Selected Customer|OPENS|Sales Invoice Manager|MSG|Total Records : 0 || Show Invoices Only : || To Date : || From Date :
SKIP_TILE|Delete Sales Invoice With Matching Condition
TILE|Clear Old Shopping Cart|OPENS|Information|MSG|Please Select Invoice to Clone
TILE|Change Customer|OPENS|Information|MSG|Please Select Invoice to Clone
FINAL|HDPOS Smart V2
```

## Open inventory (if captured)

```
WINDOW=Sales Invoice Manager
CTRL|Window.8||en=en|L=561|T=276|W=798|H=521|
CTRL|Window.8||en=en|L=561|T=356|W=798|H=441|
CTRL|Window.8||en=en|L=561|T=454|W=798|H=306|
CTRL|SCROLLBAR||en=en|L=562|T=742|W=779|H=17|
CTRL|SCROLLBAR||en=en|L=1341|T=455|W=17|H=287|
CTRL|Window.8||en=en|L=561|T=453|W=798|H=1|
CTRL|Window.8||en=en|L=561|T=760|W=798|H=37|
CTRL|Window.8||en=en|L=561|T=760|W=798|H=37|
CTRL|STATIC||en=en|L=929|T=765|W=66|H=13|Next Page
CTRL|STATIC||en=en|L=902|T=782|W=116|H=15|Showing "12" Records
CTRL|Window.8||en=en|L=561|T=356|W=798|H=97|
CTRL|Window.8||en=en|L=561|T=356|W=541|H=97|
CTRL|Window.8||en=en|L=561|T=356|W=541|H=97|
CTRL|BUTTON|push|en=en|L=969|T=365|W=78|H=17|Web Order
CTRL|BUTTON|push|en=en|L=878|T=365|W=91|H=17|Not Delivered
CTRL|BUTTON|push|en=en|L=806|T=365|W=71|H=17|Delivered
CTRL|BUTTON|push|en=en|L=740|T=365|W=65|H=17|Pending
CTRL|STATIC||en=en|L=565|T=365|W=107|H=13|Show Invoices Only :
CTRL|BUTTON|push|en=en|L=675|T=365|W=62|H=17|Cleared
CTRL|Window.8||en=en|L=1102|T=356|W=257|H=97|
CTRL|BUTTON|push|en=en|L=1327|T=422|W=24|H=22|->
CTRL|BUTTON|push|en=en|L=1304|T=422|W=24|H=22|!
CTRL|BUTTON|push|en=en|L=1237|T=422|W=68|H=22|Search
CTRL|EDIT||en=en|L=1112|T=423|W=121|H=20|
CTRL|Window.8||en=en|L=561|T=323|W=798|H=33|
CTRL|SysDateTimePick32||en=en|L=839|T=330|W=105|H=20|12/12/2026
CTRL|STATIC||en=en|L=775|T=333|W=61|H=13|To Date :
CTRL|SysDateTimePick32||en=en|L=643|T=330|W=105|H=20|12/12/2026
CTRL|STATIC||en=en|L=566|T=333|W=73|H=13|From Date :
CTRL|BUTTON|push|en=en|L=963|T=332|W=78|H=17|Apply Date
CTRL|Window.8||en=en|L=561|T=276|W=798|H=47|
CTRL|Window.8||en=en|L=561|T=276|W=771|H=47|toolStrip1
CTRL|Window.8||en=en|L=1332|T=276|W=27|H=47|
CTRL|BUTTON|push|en=en|L=1334|T=279|W=22|H=22|
TILE|Idx=1|Dis=False|Cx=22|Cy=23|View Invoice
TILE|Idx=2|Dis=False|Cx=66|Cy=23|Cancel Invoice
TILE|Idx=3|Dis=True|Cx=110|Cy=23|Mark As Delivered
TILE|Idx=4|Dis=False|Cx=154|Cy=23|Mark As Not Delivered
TILE|Idx=6|Dis=False|Cx=221|Cy=23|securedToolStripButton1
TILE|Idx=7|Dis=False|Cx=265|Cy=23|securedToolStripButton2
TILE|Idx=10|Dis=False|Cx=376|Cy=23|Clone Invoice
TILE|Idx=11|Dis=False|Cx=420|Cy=23|Delete Invoice
TILE|Idx=13|Dis=False|Cx=508|Cy=23|Missing Sales Invoice Numbers
TILE|Idx=14|Dis=False|Cx=552|Cy=23|securedToolStripButton1
TILE|Idx=15|Dis=False|Cx=596|Cy=23|Complete Export Item
TILE|Idx=16|Dis=False|Cx=640|Cy=23|Receive Payment For Selected Customer
TILE|Idx=18|Dis=False|Cx=707|Cy=23|Delete Sales Invoice With Matching Condition
TILE|Idx=19|Dis=False|Cx=-561|Cy=-276|Clear Old Shopping Cart
TILE|Idx=20|Dis=False|Cx=-561|Cy=-276|Change Customer
TILE|Idx=21|Dis=False|Cx=-561|Cy=-276|Show Invoice KOTs
TILE|Idx=23|Dis=False|Cx=-561|Cy=-276|Show All KOTs
TILE|Idx=24|Dis=False|Cx=-561|Cy=-276|Mark In Progress Invoice As Held
TILE|Idx=25|Dis=False|Cx=-561|Cy=-276|Download Pdf
```

## Notes

- Generated from live probe pass. Prefer this over shallow button_audit when they conflict.
- Destructive Save/Print/Delete/OK-on-change skipped unless noted as validation-only Information.
- Child windows documented at open-level only unless listed in probes.
