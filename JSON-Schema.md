# JSON Schema for import

## Root

Every file you want to import is a list of pages (`[]`)

## `Page`

*Required:*

* `title` (`String`)

*Optional:*

* `description` (`String?=null`)
* `canBeDisabled` (`Boolean=true`): You can set this to false if the page shouldn't contain an enable/disable button
* `items` (`Item[]=[]`): List of items contained in this page

## `Item`

*Required:*

* `name` (`String`)
* `type` (`String`; See types below)

*Optional:`

* `description` (`String?=null`) *Unused*
* `icon` (`Enum?=null`; See available icons)

An item can have the following types:

### `separator`

*A separator is just a visual separator and is only displayed with text*

### `slider`

*Optional:*

* `default` (`Float=0F`)
* `min` (`Float=0F`) *Unused*
* `max` (`Float=1F`) *Unused*

### `checkbox`

*Optional:*

* `default` (`Boolean=false`)

## Icons

As of now, the following icons are available:
```
    SettingsBrightness
    VolumeUp
    VolumeDown
    Equalizer
    AutoAwesome
    HdrPlus
    HdrWeak
    HdrStrong
    AutoFpsSelect
    ViewInAr
    UnfoldMore
    UnfoldLess
    LocationSearching
```