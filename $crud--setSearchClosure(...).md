# $crud->setSearchClosure(...)


Define your query for searching.
```php
    $crud->setSearchClosure(function ($start, $rowPerPage, $keyword, $sortField, $sortOrder) {

        // SQL
        return R::convertToBeans("product", R::getAll("SELECT * FROM product WHERE name LIKE ?", [
            "%$keyword%"
        ]));

        // Bean
        //return R::find("product", " name LIKE ?", [ "%$keyword%" ]);
    });
```

Define the total count of result records:

```php
    $crud->setSearchResultCountClosure(function ($keyword) {

        return R::getCell("SELECT COUNT(*) FROM product WHERE name LIKE ?", [
            "%$keyword%"
        ]);

        // Lazy: Without Paging
       return 1;
    });

```