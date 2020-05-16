DRAFT

# Quick Start your TYPO3 Project with Bootstrap Package and a Sitepackage

This guide explains to setup your new TYPO3 project with Bootstrap Package and a Sitepackage from scratch with the help of DDEV Local on your local computer. Once you have finished you can deploy it to a hoster of your choice.

## System Requirements

* [DDEV Local and Docker](https://ddev.readthedocs.io/en/stable/)
* Editor of your choice like [Visual Studio Code](https://code.visualstudio.com/Download) or [PhpStorm](https://www.jetbrains.com/de-de/phpstorm/download/)

## Setup

* Create a project folder, this is usualy done in your user home or a sub folder but every place is possible
* Create a folder `packages` in your project folder
* Go to the [Sitepackage Builder](https://www.sitepackagebuilder.com/new/), create your personal Sitepackage and save it to the `packages` folder. Remeber the Composer name of your Sitepackage shown after the creation, you will need it later
* Extract your Sitepackage into a subfolder, usualy the name of your Sitepackage
* Head to your newly created project folder with your favorite shell or your integrated shell of your editor and run the following commands:

```
ddev config --project-type=typo3 --docroot=public --create-docroot=true
ddev composer create "typo3/cms-base-distribution:^10" --no-install
ddev composer config repositories.local path "packages/*"
ddev composer require "my-company/mysitepackage:@dev"
ddev exec touch public/FIRST_INSTALL
ddev launch
```
