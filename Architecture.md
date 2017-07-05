The code is divided across numerous repositories:

Core
----

Shared/base projects.

- [Core](https://github.com/CHDKUtil/Net.Chdk.Core)
  - [Shared](https://github.com/CHDKUtil/Net.Chdk.Core/tree/master/src/Net.Chdk.Core)
  - [Core](https://github.com/CHDKUtil/Net.Chdk.Core/tree/master/src/Net.Chdk.Core)
- [Json](https://github.com/CHDKUtil/Net.Chdk.Json)

Model
-----

Data models.

- [Card](https://github.com/CHDKUtil/Net.Chdk.Model.Card) - card model
- [Category](https://github.com/CHDKUtil/Net.Chdk.Model.Category) - category model
- [Software](https://github.com/CHDKUtil/Net.Chdk.Model.Software) - model for the [[software metadata proposal]]
- [Camera](https://github.com/CHDKUtil/Net.Chdk.Model.Camera) - model for the [[camera metadata proposal]]
- [CameraModel](https://github.com/CHDKUtil/Net.Chdk.Model.CameraModel) - model for the [[camera model metadata proposal]]

Providers
---------

Data providers.

- APIs
  - [Category.Core](https://github.com/CHDKUtil/Net.Chdk.Providers.Category.Core) - category data provider API
  - [Product.Core](https://github.com/CHDKUtil/Net.Chdk.Providers.Product.Core) - product data provider API
  - [Boot.Core](https://github.com/CHDKUtil/Net.Chdk.Providers.Boot.Core) - boot data provider API
  - [CameraModel.Core](https://github.com/CHDKUtil/Net.Chdk.Providers.CameraModel.Core) - camera model provider API
  - [Crypto.Core](https://github.com/CHDKUtil/Net.Chdk.Providers.Crypto.Core) - cryptography provider API
  - [Software.Core](https://github.com/CHDKUtil/Net.Chdk.Providers.Software.Core) - software data provider API

- Implementations
  - [Category](https://github.com/CHDKUtil/Net.Chdk.Providers.Category) - category data provider
  - [Product](https://github.com/CHDKUtil/Net.Chdk.Providers.Product) - product data provider
  - [Boot](https://github.com/CHDKUtil/Net.Chdk.Providers.Boot) - boot data provider
  - [CameraModel](https://github.com/CHDKUtil/Net.Chdk.Providers.CameraModel) - camera model providers
  - [Crypto](https://github.com/CHDKUtil/Net.Chdk.Providers.Crypto) - cryptography provider
  - [Software](https://github.com/CHDKUtil/Net.Chdk.Providers.Software) - software data providers
      - [Software.Product](https://github.com/CHDKUtil/Net.Chdk.Providers.Software.Product) - base classes for product-specific data providers
      - [Software.Chdk](https://github.com/CHDKUtil/Net.Chdk.Providers.Software.Chdk) - CHDK software data providers
      - [Software.Ml](https://github.com/CHDKUtil/Net.Chdk.Providers.Software.Ml) - ML software data providers
      - [Software.Sdm](https://github.com/CHDKUtil/Net.Chdk.Providers.Software.Sdm) - SDM software data providers

Detectors
---------

Metadata detectors.

- APIs
  - [Card.Core](https://github.com/CHDKUtil/Net.Chdk.Detectors.Card.Core) - card detector API
  - [Software.Core](https://github.com/CHDKUtil/Net.Chdk.Detectors.Software.Core) - software detector APIs
  - [Camera.Core](https://github.com/CHDKUtil/Net.Chdk.Detectors.Camera.Core) - camera detector APIs
  - [CameraModel.Core](https://github.com/CHDKUtil/Net.Chdk.Detectors.CameraModel.Core) - camera model detector APIs

- Implementations
  - [Core](https://github.com/CHDKUtil/Net.Chdk.Detectors.Core) - base metadata detector
  - [Card](https://github.com/CHDKUtil/Net.Chdk.Detectors.Card) - card detector
  - [Software](https://github.com/CHDKUtil/Net.Chdk.Detectors.Software) - software detectors
      - [Software.Binary](https://github.com/CHDKUtil/Net.Chdk.Detectors.Software.Binary) - base classes for product-specific software detectors
      - [Software.Chdk](https://github.com/CHDKUtil/Net.Chdk.Detectors.Software.Chdk) - CHDK software detectors
      - [Software.Fhp](https://github.com/CHDKUtil/Net.Chdk.Detectors.Software.Fhp) - 400plus software detectors
      - [Software.Ml](https://github.com/CHDKUtil/Net.Chdk.Detectors.Software.Ml) - ML software detectors
      - [Software.Sdm](https://github.com/CHDKUtil/Net.Chdk.Detectors.Software.Sdm) - SDM software detectors
  - [Camera](https://github.com/CHDKUtil/Net.Chdk.Detectors.Camera) - camera detectors
  - [CameraModel](https://github.com/CHDKUtil/Net.Chdk.Detectors.CameraModel) - camera model detectors


Validators
----------

Metadata validators.

- APIs
  - [Core](https://github.com/CHDKUtil/Net.Chdk.Validators.Core) - generic validator API

- Implementations
  - [Base](https://github.com/CHDKUtil/Net.Chdk.Validators.Base) - base class for metadata validators
  - [Software](https://github.com/CHDKUtil/Net.Chdk.Validators.Software) - software metadata validator
  - [Camera](https://github.com/CHDKUtil/Net.Chdk.Validators.Camera) - camera metadata validator
  - [CameraModel](https://github.com/CHDKUtil/Net.Chdk.Validators.CameraModel) - camera model metadata validator


Watchers
--------

System watchers.

- APIs
  - [Volume.Core](https://github.com/CHDKUtil/Net.Chdk.Watchers.Volume.Core) - volume watcher API

- Implementations
  - [Volume](https://github.com/CHDKUtil/Net.Chdk.Watchers.Volume) - volume watcher
