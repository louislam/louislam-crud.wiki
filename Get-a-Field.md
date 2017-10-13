* **Available Version:** 1.0+
* **Used In:** 
    * [☓] Global
    * [✓] Route
    * [✓] Create
    * [✓] Edit
    * [✓] Delete

***

Get a Field object. If the Field is not existing, it will create one.

```php
$crud->add("product", function () use ($crud) {
    $field = $crud->field("product_name");
});
```