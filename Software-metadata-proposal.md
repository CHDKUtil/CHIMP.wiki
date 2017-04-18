A file named SOFTWARE.JSN of the following form in the root directory (the indentation is optional):

```JavaScript
{
  "product": {
    "name": "CHDK",
    "version": "1.4.1.4768",
    "created": "2017-03-12T23:42Z",
    "language": "en"
  },
  "camera": {
    "platform": "ixus125_elph110hs",
    "revision": "101a"
  },
  "build": {
    "type": "full",
    "status": "alpha"
  },
  "compiler" : {
    "name": "GCC",
    "version": "4.8.3"
  },
  "source": {
    "name": "CHDK",
    "channel": "stable",
    "url": "http://mighty-hoernsche.de"
  },
  "notes": [ "Disabled raw in auto mode" ]
}
```

Properties:
-----------

* `product` - mapping, product details:
  * `name` - string, product name (e.g. "CHDK" or "SDM")
  * `version` - string, product version (four integers separated by periods)
  * `created` - string, UTC product creation date (ISO 8601)
  * `language` - string, product language (IETF BCP-47)
* `camera` - mapping, product-specific camera details:
  * `platform` - string, platform name (e.g. "n" or "n_facebook")
  * `revision` - string, firmware revision (e.g. "100d" or "100e")
* `build` - mapping, build details:
  * `type` - string, build type ("full" or "update")
  * `status` - string, build status (optional, e.g. "alpha")
* `compiler` - mapping, compiler details:
  * `name` - string, compiler name (e.g. "GCC")
  * `version` - string, compiler version (e.g. "4.8.3")
* `source` - mapping, source distribution details (optional, may be absent in manual builds):
  * `name` - string, distribution name (e.g. "CHDK" or "CHDK_DE")
  * `channel` - string, distribution type (e.g. "stable" or "trunk")
  * `url` - string, download page address
* `notes` - string array, list of changes specific to version and camera

Remarks:
--------

1. `notes` are a nice-to-have for the update scenario. However, that would require some sort of an API for getting the whole history going back to a specific version.

Possible additions:
-------------------

* additional compiler details
* a hash of the remaining contents of the ZIP archive and a digital signature.
