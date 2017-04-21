The [[metadata directory|Metadata proposals]] shall contain a file named `MODEL.JSN` of the following form (the indentation is optional):

```JavaScript
{
  "version": "1.0",
  "names": [
    "Canon PowerShot ELPH 115 IS",
    "Canon IXUS 132",
    "Canon IXY 90F"
  ]
}
```

Properties
----------

* `version` - string, must be `1.0`
* `names` - string array, camera model names

Reference implementation
------------------------
[Net.Chdk.Model.CameraModel](https://github.com/CHDKUtil/Net.Chdk.Model.CameraModel)
