## Router class
### Requirements
To create your own router, you need lists of pages accepted for : 
- Page Content (HTML/PHP)
- Styles (CSS)
- Scripts (JS or other)
- Page of access code required to get the page (else, return 401 or 403 http/https error)

To include the file, you must declare a folder for each type of file : 

```php
<?php
 $pagesFolder = "./your_folder_direction_here";
 $stylesFolder = "./your_folder_direction_here";
 $scriptsFolder = "./your_folder_direction_here";
?>
```

For each list, you need this template of array :
```php 
$anArray = [
   "Key" => "File to include" //From the folder you declare sooner
]

//For code access : 
$anArrayOfAccess = [
  "key" => value
];
```
### Create router
Then, create a Router object :
```php
<?php
  $pagesFolder = "./your_folder_direction_here";
  $stylesFolder = "./your_folder_direction_here";
  $scriptsFolder = "./your_folder_direction_here";

  $whiteListOfPage = [];
  $whiteListOfStyle = [];
  $whiteListOfScript = [];
  $whiteListOfCodeAccess = [];

  $router = new Router($whiteListOfPage, $whiteListOfStyle, $whiteListOfScript, $whiteListOfCodeAccess, $pagesFolder, $stylesFolder, $scriptsFolder);
?>
```

### Create links an redirection 

Now that your router is ready to be used, let's start with classic link function : 
