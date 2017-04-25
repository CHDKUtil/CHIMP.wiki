The [[metadata directory|Metadata proposals]] shall contain a file named `SOFTWARE.JSN` of the following form (the indentation is optional):

```JavaScript
{
  "version": "1.0",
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
    "name": "full",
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
  }
}
```

Properties
----------

* `version` - string, must be `1.0`
* `product` - mapping, product details:
  * `name` - string, product name (e.g. `CHDK` or `SDM`)
  * `version` - string, product version (four integers separated by periods)
  * `created` - string, UTC product creation date (ISO 8601)
  * `language` - string, product language (IETF BCP-47)
* `camera` - mapping, product-specific camera details:
  * `platform` - string, platform name (e.g. `n` or `n_facebook`)
  * `revision` - string, firmware revision (e.g. `101a`)
* `build` - mapping, build details:
  * `name` - string, build name (`full` or empty string)
  * `status` - string, build status (e.g. `alpha` or `beta`, empty string in final builds)
* `compiler` - mapping, compiler details (optional):
  * `name` - string, compiler name (e.g. `GCC`)
  * `version` - string, compiler version (e.g. `4.8.3`)
* `source` - mapping, source distribution details (N/A in manual builds):
  * `name` - string, distribution name (e.g. `CHDK` or `CHDK_DE`)
  * `channel` - string, distribution type (e.g. `stable` or `trunk`)
  * `url` - string, download page address

Possible additions
------------------

* `notes` - string array, list of changes specific to version and camera (e.g. `[ "Disabled raw in auto mode" ]`) for use in the update scenario. However, that would require some sort of an API for getting the whole history going back to a specific version.

References
----------

* Model: [Net.Chdk.Model.Software](https://github.com/CHDKUtil/Net.Chdk.Model.Software)
* Implementaion: [Net.Chdk.Detectors.Software](https://github.com/CHDKUtil/Net.Chdk.Detectors.Software)