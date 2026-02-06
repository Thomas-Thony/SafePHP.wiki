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

### Create links and redirection 

Now that your router is ready to be used, let's start with classic link function : 

```php
<?php
  //We consider here the router object is already created
  /*
    Params: 
    1. Type of ressource (page, style or script), 
    2. Index of the element on the list 
    3. If the type of ressource choosen is page, then give a name to the link to display. Otherwise, we don't need it.
  */ 
  
  $router->createLink("page", 3, "link"); 
  $router->createLink("style", 4);
  $router->createLink("script", 5);
?>
```
Now, we can do a proper redirection with the **linkTo** function : 

```php
<?php
   /*
      Params : 
        1. The index of the list
        2. The session to verify if it's validate or not
   */
   $router->linkTo("6", $_SESSION["you_session"]);
?>
```