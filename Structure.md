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
        * Routes.php
      * ModelObservers
        * Observers for model events.
      * Providers
        * ModelServiceProvider.php
        * RouteServicePrivder.php
      * Repositories
        * [Repositories_files]
      * [Models_files]