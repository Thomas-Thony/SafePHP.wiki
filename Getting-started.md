## Before anything !
By reading this wiki, we consider that you already saw the README and has every requirements, otherwise, please refer to the [requirements](https://github.com/Thomas-Thony/SafePHP?tab=readme-ov-file#requirements).

From now, we also consider that you created you PHP project, and sets you IDE, ready to code.

The first thing to use this library is obviously to install it like said on the [installation](https://github.com/Thomas-Thony/SafePHP?tab=readme-ov-file#installation).



Once done, you can start the configuriation !

## SafePHP's structure
Once installed, you'll see a **vendor** folder on the root folder, as SafePHP uses several dependencies, there are several folders present there : \
vendor \
├── bin \
├── composer \
├── graham-campbell\
├── phar-io\
├── phpdocumentor\
├── phpmailer\
├── phpoption \
├── symphony\
├── thomas-thony\
├── vlucas\
└── autoload.php 

Now let's take a closer look to the thomas-thony folder, the sub-folder safephp will open and you will see this structure : \
thomas-thony\safephp \
├── .github \
├── .vscode \
├── Components\
├── config\
├── Pages\
├── scripts\
├── src\
├── styles \
├── tests

To start the configuration, we will dive into the **config** folder : \
config\
├── .env.example\
├── .htaccess \
├── php.ini \
├── router.php

### Use environnement variables