* **Available Version:** 1.0+
* **Used In:** 
    * [☓] Global
    * [✓] Route
    * [✓] Create
    * [✓] Edit
    * [☓] Delete

***

Show which field in the datatable, edit page and create page

```php
$crud->add("product", function () use ($crud) {
    $crud->showFields([
        "code",
        "name",
        "price"
    ]);
});
```