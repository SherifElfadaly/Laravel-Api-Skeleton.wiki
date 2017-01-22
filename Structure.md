## Module Structure
### File structure
All modules share this structure, some modules may have additional folders.
* Modules
  * V[number]
    * [Module_name]
      * Database
        * Migrations
          * [Migrations_files]
      * Http
        * Controllers
          * [Controllers_files]
      * ModelObservers
        * Observers for model events.
      * Providers
        * ModelServiceProvider.php
        * RouteServicePrivder.php
      * Repositories
        * [Repositories_files]
      * Routes
        * api.php
        * web.php
      * [Models_files]