Nexi has a semi opinionated structure.  Below you can see a high level view of the folder/file layout and features:

* **assets/** - this is the default [static asset](https://github.com/tswayne/nexi/wiki/Assets) directory.
* **migrations/** - contains your [db migrations](https://github.com/tswayne/nexi/wiki/Migrations).
* **src/** - everything else in your application will fall into this directory.  Having one top level "source code" directory makes it very easy to organize and find your application code without clutter or fragmentation.
  * **config/**
    * **initializers/**
    * **boot.js**
    * **error-reporter.js**
    * **logger.js**
  * **app/** - this is where the core mvc pieces are housed.
    * **controllers/**
    * **models**
    * **views**
  * **decorators/**
  * **middleware**
    * **app/**
    * **pre-request/**
    * **post-request/**
  * **routes.js**