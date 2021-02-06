Nexi has a semi opinionated structure.  Below you can see a high level view of the folder/file layout and features:

* **assets/** - this is the default [static asset](https://github.com/tswayne/nexi/wiki/Assets) directory.
* **migrations/** - contains your [db migrations](https://github.com/tswayne/nexi/wiki/Migrations).
* **src/** - everything else in your application will fall into this directory.  Having one top level "source code" directory makes it very easy to organize and find your application code without clutter or fragmentation.
  * **config/** - application and startup [configuration](https://github.com/tswayne/nexi/wiki/Configuration)
    * **config.js**
    * **boot.js**  - enables defining logic to run at [startup](https://github.com/tswayne/nexi/wiki/Boot)
    * **error-reporter.js**
    * **logger.js**
    * **initializers/**     
  * **app/** - this is where the core mvc pieces are housed.
    * **controllers/** - nexi will look here for controller/actions specified in routes - [docs](https://github.com/tswayne/nexi/wiki/Controllers)
    * **models/**
    * **views/**
      * **helpers/**
      * **layout/**
  * **decorators/**
  * **middleware**
    * **app/**
    * **pre-request/**
    * **post-request/**
  * **routes.js** - the router is the backbone of this framework and provides a wide range of functionality for handling application routing & middleware in a simple & clean manner - [docs](https://github.com/tswayne/nexi/wiki/Router)