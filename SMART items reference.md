Goal of this page is to know more on meaning of each SMART item. Also, here is described how pi-control determines per-item status according to provided information.

Each item comes with up to 3 indicators: _value_, _worst_, _threshold_.

An information source : http://en.wikipedia.org/wiki/S.M.A.R.T.

## (1) Health Status
No _worst_ nor _threshold_ indicators are available.

### Status
Should be interpreted 'as is' . So, same as _value_.

## (2) Media Wearout Indicator
Seems that it's only provided with SSDs. See http://www.thomas-krenn.com/en/wiki/SMART_attributes_of_Intel_SSDs

### Status (experimental!)
* **WARN**: 1 <_value_ <= 10
* **OK**: _value_ > 10
* **KO**: _value_ = 1

## (3) Write Error Count
Values not always available.

### Status
* **WARN**: _worst_ <= _threshold_
* **OK**: _value_ > _threshold_
* **KO**: _value_ < _threshold_

## (4) Read Error Count

### Status
See item 3: Write Error Count.

## (5) Power-on Hours
_worst_ is always equal to _value_. _threshold_ is always 0.

### Status
* **OK**: _value_ > _threshold_
* **KO**: _value_ = _threshold_

A more accurate status would be returned if item unit remains the same between manufacturers.

## (6) Power Cycle Count

### Status
* **WARN**: _worst_ <= _threshold_
* **OK**: _value_ > _threshold_
* **KO**: _value_ < _threshold_

## (7) Reallocated Sector Count

### Status
* **WARN**: _worst_ <= _threshold_
* **OK**: _value_ > _threshold_
* **KO**: _value_ < _threshold_

## (8) Raw Read Error Rate

### Status
* **WARN**: _worst_ <= _threshold_
* **OK**: _value_ > _threshold_
* **KO**: _value_ < _threshold_

## (9) Drive Temperature
_threshold_ seems to be always equal to 0...

### Status
* **WARN**: _worst_ <= _threshold_
* **OK**: _value_ > _threshold_
* **KO**: _value_ < _threshold_

## (10) Driver Rated Max Temperature

### Status
* **WARN**: _worst_ <= _threshold_
* **OK**: _value_ > _threshold_
* **KO**: _value_ < _threshold_

## (11) Write Sectors TOT Count
_threshold_ seems to be always equal to 0...

### Status
* **WARN**: _worst_ <= _threshold_
* **OK**: _value_ > _threshold_
* **KO**: _value_ < _threshold_

## (12) Read Sectors TOT Count
Values not always available.

### Status
* **WARN**: _worst_ <= _threshold_
* **OK**: _value_ > _threshold_
* **KO**: _value_ < _threshold_

## (13) Initial Bad Block Count

### Status
* **WARN**: _worst_ <= _threshold_
* **OK**: _value_ > _threshold_
* **KO**: _value_ < _threshold_
