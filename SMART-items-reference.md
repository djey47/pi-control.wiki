Goal of this page is to know more on meaning of each SMART item. Also, here is described how pi-control determines per-item status according to provided information.

Each item comes with up to 3 indicators: value, worst, threshold.

## (1) Health Status
No worst, nor threshold indicators are available.

### Status
Should be interpreted 'as is' . So, same as value.

## (4) Read Error Count

### Status
* WARN: worst <= threshold 
* OK : value >= threshold
* KO : value < threshold


