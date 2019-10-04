The [[metadata directory|Metadata proposals]] shall contain a file named `SOFTWARE.JSN` of the following form (the indentation is optional):

```JavaScript
{
  "version": "1.0",
  "category": {
    "name": "PS"
  },
  "product": {
    "name": "CHDK",
    "version": "1.4.1.4788",
    "versionPrefix": null,
    "versionSuffix": null,
    "created": "2017-04-13T06:47:30Z",
    "language": "en"
  },
  "camera": {
    "platform": "ixus870_sd880",
    "revision": "101a"
  },
  "build": {
    "name": "full",
    "status": "",
    "changeset": "4788",
    "creator": null
  },
  "compiler" : {
    "name": "GCC",
    "platform": "arm-none-eabi",
    "version": "4.8.3"
  },
  "source": {
    "name": "CHDK",
    "channel": "release",
    "url": "http://mighty-hoernsche.de/"
  },
  "encoding": {
    "name": "dancingbits",
    "data": "0x35270164"
  },
  "hash": {
    "name": "sha256",
    "values": {
      "diskboot.bin" : "c103034c6519735105e3bdeef183a4f80775f4cf1f3602e1e94c30926946dd75"
    }
  }
}
```

Properties
----------

* `version` - string, must be `1.0`
* `category` - mapping, category details:
  * `name` - string, category name (`EOS`,`PS`, or `SCRIPT`, must match the subdirectory)
* `product` - mapping, product details:
  * `name` - string, product name (e.g. `CHDK` or `SDM`)
  * `version` - string, product version (2-4 integers separated by periods)
  * `versionPrefix` - string, product version prefix (e.g. `Nightly`)
  * `versionSuffix` - string, product version prefix (e.g. `Beta4`)
  * `created` - string, UTC product creation date (ISO 8601)
  * `language` - string, product language (IETF BCP-47)
* `camera` - mapping, product-specific camera details:
  * `platform` - string, platform name (e.g. `n` or `n_facebook`)
  * `revision` - string, firmware revision (e.g. `101a`)
* `build` - mapping, build details (optional in scripts):
  * `name` - string, build name (`full` or empty string)
  * `status` - string, build status (e.g. `alpha` or `beta`, empty string in final builds)
  * `changeset` - string, build changeset (commit number in SVN, object ID in Mercurial)
  * `creator` - string, build creator (e.g. `jenkins@nightly`)
* `compiler` - mapping, compiler details (optional):
  * `name` - string, compiler name (e.g. `GCC`)
  * `platform` - string, target architecture (e.g. `arm-none-eabi`)
  * `version` - string, compiler version (e.g. `4.8.3`)
* `source` - mapping, source distribution details (N/A in scripts and manual builds):
  * `name` - string, distribution name (e.g. `CHDK` or `CHDK_DE`)
  * `channel` - string, distribution type (`release` or `trunk` for CHDK, empty string for others)
  * `url` - string, download page address
* `encoding` - mapping, binary encoding details (optional):
  * `name` - string, encoding algorithm name (`dancingbits` or empty string)
  * `data` - string, hexadecimal encoding key (lowercase, N/A if `name` is empty)
* `hash` - mapping, binary hash details:
  * `name` - string, hash algorithm name (`sha256`, `sha384` or `sha512`)
  * `values` - mapping, hash values:
    * key - string, relative path to the binary file (lowercase, directory separator is `/`)
    * value - string, hexadecimal hash value (lowercase, unprefixed)

Possible additions
------------------

* `notes` - string array, list of changes specific to version and camera (e.g. `[ "Disabled raw in auto mode" ]`) for use in the update scenario. However, that would require some sort of an API for getting the whole history going back to a specific version.

References
----------

* Model: [Net.Chdk.Model.Software](https://github.com/CHDKUtil/CHIMP/tree/master/src/Net.Chdk.Model.Software)
* Detector: [Net.Chdk.Detectors.Software](https://github.com/CHDKUtil/CHIMP/tree/master/src/Net.Chdk.Detectors.Software)
* Validator: [Net.Chdk.Validators.Software](https://github.com/CHDKUtil/CHIMP/tree/master/src/Net.Chdk.Validators.Software)