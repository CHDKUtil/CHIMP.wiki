### This proposal has been RETIRED and is only retained for reference.

The [[metadata directory|Metadata proposals]] shall contain a file named `CAMERA.JSN` of the following form (the indentation is optional):

```JavaScript
{
  "version": "1.0",
  "base": {
    "make": "Canon",
    "model": "Canon IXUS 127 HS"
  },
  "canon": {
    "modelId": "0x3190000",
    "firmwareRevision": "0x1010100"
  }
}
```

Properties
----------

* `version` - string, must be `1.0`
* `base` - mapping, base camera details:
  * `make` - string, camera manufacturer
  * `model` - string, camera model name
* `canon` - mapping, Canon-specific camera details:
  * `modelId` - string, prefixed hexadecimal Canon model ID
  * `firmwareRevision` - string, prefixed hexadecimal Canon firmware revision

References
----------

* Model: [Net.Chdk.Model.Camera](https://github.com/CHDKUtil/Net.Chdk.Model.Camera)
* Detector: [Net.Chdk.Detectors.Camera](https://github.com/CHDKUtil/Net.Chdk.Detectors.Camera)
* Validator: [Net.Chdk.Validators.Camera](https://github.com/CHDKUtil/Net.Chdk.Validators.Camera)
