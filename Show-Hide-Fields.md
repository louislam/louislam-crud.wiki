* **Available Version:** 1.0+
* **Used In:** 
    * [☓] Global
    * [✓] Config Closure
    * [✓] Route Closure
    * [✓] Create / Edit / ListView Closure
***

Show fields in the list view, edit page and create page.

```php
    $crud->showFields([
        "code",
        "name",
        "price"
    ]);
```

Hide fields.
```php
    $crud->hideFields([
        "id",
        "quantity"
    ]);
```