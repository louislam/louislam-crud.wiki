* Config Closure apply to all route.

```php
<?php
require "vendor/autoload.php";
use LouisLam\CRUD\SlimLouisCRUD;
use RedBeanPHP\R;

R::setup( 'mysql:host=localhost;dbname=mydatabase', 'user', 'password');

$crud = new SlimLouisCRUD();

/*
 * Here is Global
 */

$crud->add("book", function () use ($crud) {
    /*
     * Here is Route Closure
     */

    $crud->listView(function () {
      /*
       * Here is ListView Closure
       */
    });

    $crud->create(function () {
      /*
       * Here is Create Closure
       */
    });

    $crud->edit(function () {
      /*
       * Here is Edit Closure
       */
    });

});

$crud->config(function () use ($crud) {
    /*
     * Here is Config Closure
     */
});

$crud->run();

```