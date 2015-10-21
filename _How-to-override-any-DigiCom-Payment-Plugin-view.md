# How to override any DigiCom Payment Plugin view
Digicom focused on users needs and has in mind to give the developer maximum flexibility to override the view and extend features.

All of our Payment Plugin support its view override option. for your information the method name is

```buildLayoutPath($layout)```

So if you want to override any payment plugin view, then just copy the tmpl file from plugin and copy it to your template.

let me show you the tmpl file path for the plugin
```sh
site/plugins/digicom_pay/plugin_name (ex: paypal)
paypal/paypal/tmpl/bootstrap2.php
paypal/paypal/tmpl/default.php

// so its gonna be like this
site/plugins/digicom_pay/paypal/paypal/tmpl/default.php
site/plugins/digicom_pay/paypal/paypal/tmpl/bootstrap2.php
```

for paypal plugin we give two template. generally its only `default.php`
so now you have to copy those files or file to this location
```sh
site/templates/default_template (your main default template for site, ex: protostar)
/protostar/html/plugins/digicom_pay/plugin_name (ex: paypal)
paypal/default.php

// so its gonna be like this
site/templates/protostar/html/plugins/digicom_pay/paypal/default.php
```
> Now you can modify the view and change its output on the checkout page.

##### Values or variables
in those view the `$vars` variable is accessible and contain all info about cart items, order info and some common params related to payment notification.
**Please handle it with care. bcs it may cause your payment problem.** 

thanks