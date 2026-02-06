# Use secret keys
## .ENV file 
### Secret class

The class secret is based on the package vlucas\dotenv.

To get the env variables, construct a Secret object like this : 

```php
<?php
  $secret = new Secret($envPath); // The complete path to your .env file
  $secret->getEnv(); // Load the .env file

  // Now you can use the classic $_ENV superglobal by doing : 
  $aKeyValue = $_ENV["Some_Key"];
?>
```