# How to build a DigiCom Payment Plugin

Welcome to the DigiCom Development. As you wish to develop a payment plugin for digicom, i'll show you steps to do it. but before that let me tell you a important thing

> 1. All DigiCom payment plugin is under `digicom_pay` group. so its located under 
```sh
plugins/digicom_pay/plugin_name
```

Now lets start to build the plugin:

#### Steps 
1. Clone the Digicom Repository from [https://github.com/themexpert/digicom](https://github.com/themexpert/digicom)
2. Copy the `src/plg_digicom_pay_paypal` to your working directory
3. Now you have a folder name: `plg_digicom_pay_paypal`, now rename it to your plugin name
ex: `plg_digicom_pay_amazon`

**and you need to rename all files, folders and content inside the files and in xml**

### Now i'll explain the `paypal` plugin structure.
```sh
plg_digicom_pay_paypal
├── language
|   ├── en-GB
|   |   ├── en-GB.plg_digicom_pay_paypal.ini
├── paypal
|   ├── tmpl
|   |   ├── bootstrap2.php
|   |   ├── default.php
|   ├── helper.php
├── paypal.php
├── paypal.xml
```

So to explain the purpose of the files is:
1. `language` folder for containing the language files
2. `paypal` folder for contain all necessary library files, vendor files, helper class and `tmpl` forder to contain view. this name will be the same name as the plugin name plg_digicom_pay_`paypal` only last word.
```sh
// common two files n folder
file   : helper.php
folder : tmpl/default.php

```
3. `paypal.php` main plugin file for joomla
4. `paypal.xml` mian xml file to contain configuration fields and setup info

to see the paypal.xml file please visit the link
[paypal.xml](https://github.com/themexpert/digicom/blob/develop/src/plg_digicom_pay_paypal/paypal.xml)

important thing is `group` is `digicom_pay`
```sh
<extension version="3.0" type="plugin" group="digicom_pay" method="upgrade">
```
rest thing is same as regular Joomla plugins

