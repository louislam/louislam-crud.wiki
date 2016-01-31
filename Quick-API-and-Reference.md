# Table of Content
1. Installation
1. [Database Setup](http://www.redbeanphp.com/index.php?p=/connection)
1. Basic Idea
1. [Quick Notes](#quick-notes)
1. [Basic Template](#basic-template)
1. LouisCRUD Functions for Creating a Structure
1. LouisCRUD Functions Used in a Route
1. Field
1. Field Type


# Quick Notes

URL Pattern: 

```
http://{your hostname}/index.php/crud/{routeName}
```

# Basic Template

```php
<?php
require "vendor/autoload.php";
use LouisLam\CRUD\SlimLouisCRUD;
use RedBeanPHP\R;

R::setup('sqlite:dbfile.db');

$crud = new SlimLouisCRUD();

$crud->add("book", function () use ($crud) {
    $crud->showFields("id", "title",  "date");
});

$crud->run();
```

# LouisCRUD Functions for Creating a Structure

| Function Name    |  Description  
| ------------- | :----| 
| add(routeName, closure, [tableName, displayName]) | |
| config(closure) | |
| run() | |
| getSlim() | |

# LouisCRUD Functions Used in a Route

| Function Name    |  Description  
| ------------- | :----| 
| field(fieldName) | |
| find(clause, data) | |
| findAll(clause) | |
| showFields([...]) | |
| hideFields([...]) | |
| hideAllFields()| |
| create(closure)| |
| edit(closure)| |
| listView(closure)| |
| notFound() | |

# Field

| Function Name    |  Description     
| ------------- | :----| 
| setDisplayName(name) | Set the display name |
| setDefaultValue(val) | |
| setValue(val) | |
| setFieldType(fieldTypeObject) | |
| show() | |
| hide() | |
| setReadOnly(true) | |
| setRequired(true) | |
| addValidator(closure) | ` function ($value, $postData) use ($crud) { } ` |


# FieldType

```php
$crud->field("active")->setFieldType(new TrueFalse());
```

| OBject Name    |  Description  
| ------------- | :----| 
| new Hidden() | Equivalent to `<input type="hidden" />` |
| new TextField() | Equivalent to `<input type="text" />` |
| new Email() | Equivalent to `<input type="email" />`. It is for HTML5 only. Be careful if you would like to use on the old browser. |
| new Date() | |
| new Password() | Equivalent to `<input type="password" />` |
| new PasswordWithConfirm() | |
| new IntegerType() |  |
| new TextArea() | |
| new CKEditor() |  |
| new TrueFalse() | |
| new RadioButton([...]) | |
| new Dropdown() | |
| new DropdownManyToOne() | |
| new CheckboxList() | |
| new CheckboxManyToMany() | |
| new Image() | |
| new GoogleMap() | |


# CRUD Object in JavaScript

```php
        $crud->addScript(<<< HTML
<script>
        crud.addValidator(function (data) {
            if (data.name != "Louis") {
                crud.addErrorMsg("You are not Louis!");
                return false;
            } else {
                return true;
            }
        });

</script>
HTML
        );
```

| OBject Name    |  Description  
| ------------- | :----| 
| crud.addValidator(callback) | Equivalent to `<input type="hidden" />` |