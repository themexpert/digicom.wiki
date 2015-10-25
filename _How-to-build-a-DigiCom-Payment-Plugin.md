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

### Some Method need to mention
```sh
// first load your autoloader or helper class
require_once(dirname(__FILE__) . '/paypal/helper.php');
```
1. `onDigicomSidebarMenuItem`
you must use this method with your info. because we want our users to have quick access to the installed plugins. this method will allow admin users to see plugin status and direct edit link.

2. `buildLayoutPath` and `buildLayout`
this two methods will be used to prepare the view and template for that output.

3. `onDigicom_PayGetHTML`
this method will be used to control variables for view and load output template

4. `onDigicom_PayProcessPayment`
this method will be called with `$data` variable. this method will be called when a notification or post received from url. and it will be responsible to return the output to DigiCom to set the payment status, order status.
```sh
$result = array(
	'order_id'		=> $data['custom'],
	'transaction_id'	=> $data['txn_id'],
	'buyer_email'		=> $data['payer_email'],
	'status'		=> $payment_status,
	'txn_type'		=> $data['txn_type'],
	'total_paid_amt'	=> $data['mc_gross'],
	'raw_data'		=> $data,
	'processor'		=> 'paypal' //must provide unique processor name.
);
```
you need to return this way the result of the payment.

5. `translateResponse` method and `translateResponse` variable 
these are used to quick response status. but it can be skipped.

6. `onDigicom_PayStorelog`
its to store log for debuging purpose