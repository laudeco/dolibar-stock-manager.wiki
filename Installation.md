To install the tool ...

# Dev
To run the tool locally.

## Requirements 
* [Docker](https://www.docker.com/products/docker-desktop)
* Having a running instance of Dolibarr with the API enables

## Steps
1. configure the parameters (`config/services.yml`)
```php
parameters:

    dolibarr_uri: 'docker.for.mac.localhost/api/index.php/' # Define the URI to API of Dolibarr.

    inventory_min: 1 #The min value for the random number before a new inventory check
    inventory_max: 1 #The max value for the random number before a new inventory check
    app_inventory_label: 'Correction du stock'  #Label for an inventory check movement
    app_mouvement_label: 'Mouvement'  #Default label for a movement
    app_barcode_type: 'code_128_reader' #The type of the barcode to choose between one of the supported type

    db_basepath: '../../data/nosql'  #The path for the storage data.
```
2. Install the dependencies
```shell
make composer-install
```
3. Execute the command
```shell
make up
```
4. Open the application
```shell
make open
````
# Production
Currently, to install the tool, you need:
* [Composer](https://getcomposer.org/)
* Have PHP running

1. Download the repository
2. Install the dependencies by running
```shell
composer install --no-dev -o
```
3. configure the parameters (`config/services.yml`)
```php
parameters:

    dolibarr_uri: 'docker.for.mac.localhost/api/index.php/' # Define the URI to API of Dolibarr.

    inventory_min: 1 #The min value for the random number before a new inventory check
    inventory_max: 1 #The max value for the random number before a new inventory check
    app_inventory_label: 'Correction du stock'  #Label for an inventory check movement
    app_mouvement_label: 'Mouvement'  #Default label for a movement
    app_barcode_type: 'code_128_reader' #The type of the barcode to choose between one of the supported type

    db_basepath: '../../data/nosql'  #The path for the storage data.
```
4. navigate to `rootProject/public/index.php`