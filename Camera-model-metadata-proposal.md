**This proposal has been RETIRED** and is only retained for reference.

The [[metadata directory|Metadata proposals]] shall contain a file named `MODEL.JSN` of the following form (the indentation is optional):

```JavaScript
{
  "version":"1.0",
  "names": [
    "Canon PowerShot SD880 IS",
    "Canon Digital IXUS 870 IS",
    "Canon IXY Digital 920 IS"
  ]
}
```

Properties
----------

* `version` - string, must be `1.0`
* `names` - string array, camera model names

References
----------

* Model: [Net.Chdk.Model.CameraModel](https://github.com/CHDKUtil/Net.Chdk.Model.CameraModel)
* Detector: [Net.Chdk.Detectors.CameraModel](https://github.com/CHDKUtil/Net.Chdk.Detectors.CameraModel)
* Validator: [Net.Chdk.Validators.CameraModel](https://github.com/CHDKUtil/Net.Chdk.Validators.CameraModel)
