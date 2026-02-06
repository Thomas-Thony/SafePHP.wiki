## Configuration's structure

To start the configuration, we will dive into the **config** folder : \
config\
├── .env.example\
├── .htaccess \
├── php.ini \
├── router.php

### Declare environnement variables
For full operation of SafePHP, make sur to rename .env.example as .env.

Here's now what the dotenv file looks like : 
```.env
#Logs section
LOGS_DIR = "Your logs folder here"

# Database logins
HOST = "Your host here"
PORT = "Your DB port here"
DB_NAME = "Your DB name here"
USER_NAME = "Your database username here"
PASSWORD_DB = "Your database password here"

# To use with the Session Class (__construct)
SESSION_SECRET_KEY = "Your secret key here"

# SMTP Serveur authentification token's
SMTP_HOST = "Your STMP Host here"
SMTP_PASSWORD = "Your SMTP Password here"
SMTP_PORT = "Your SMTP Port here" # Note: The default one is 465, if you enabled `SMTPSecure = PHPMailer::ENCRYPTION_STARTTLS`, please use port 587 
```
Replace each text "Your ..... here" by the actual value.

### PHP Configuration and Apache setup
To make php.ini and apache configuration files efficients, put them on the root of your project, you can modify them as much as you want.

### Router php
The router.php file is used to navigate between Test pages of each classes.

### Database Configuration
SafePHP use by default some prepared SQL requests.
In fact, the library needs : 
- A table named "users"
- Fields called 'name', 'email' and 'password'
