Goal of this page is to know more on meaning of each SMART item. Also, here is described how pi-control determines per-item status according to provided information.

Each item comes with up to 3 indicators: _value_, _worst_, _threshold_.

## (1) Health Status
No _worst_ nor _threshold_ indicators are available.

### Status
Should be interpreted 'as is' . So, same as _value_.

## (2) Media Wearout Indicator
Can't be tested as all indicators are N/A.

### Status
Always returns **UNAVAIL**

## (3) Write Error Count

Values not always available.

### Status
* **WARN**: _worst_ <= _threshold_
* **OK**: _value_ > _threshold_
* **KO**: _value_ < _threshold_

## (4) Read Error Count

### Status
See item 3: Write Error Count.

