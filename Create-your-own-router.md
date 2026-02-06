## Router class
### Requirements
To create your own router, you need lists of pages accepted for : 
- Page Content (HTML/PHP)
- Styles (CSS)
- Scripts (JS or other)

To include the file, you must declare a folder for each type of file : 

```php
<?php
 $pagesFolder = "./your_folder_direction_here";
 $stylesFolder = "./your_folder_direction_here";
 $scriptsFolder = "./your_folder_direction_here";
?>
```

For each list, you need this template of array : 
$anArray = [
   "Key" => "File to include" //From the folder you declare sooner
]

### Create router
Then, create a Router object :
```php
<?php


 $whiteListOfPage = [];
 $whiteListOfStyle = [];
 $whiteListOfScript = [];

 $router = new Router();
?>
```