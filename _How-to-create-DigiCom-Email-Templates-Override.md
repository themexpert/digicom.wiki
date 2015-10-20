# How to create DigiCom Email Templates Override

First you need to understand the way DigiCom Email Templating works. Let me show you the template location and folder structure for default email Template. 
```sh
Joomla (root)
├── components
|   ├── com_digicom
|   |   ├── emails
|   |   |   ├── admin-order.php
|   |   |   ├── cancel-order.html.php
|   |   |   ├── cancel-order.raw.php
|   |   |   ├── complete-order.html.php
|   |   |   ├── complete-order.raw.php
|   |   |   ├── new-order.html.php
|   |   |   ├── new-order.raw.php
|   |   |   ├── process-order.html.php
|   |   |   ├── process-order.raw.php
|   |   |   ├── refund-order.html.php
|   |   |   ├── refund-order.raw.php
|   |   |   ├── preview.php
|   |   |   ├── index.html
```

So to override the `default` template you need to copy the `emails` folder and its content to
```sh
Joomla => templates => protostar(* or your default template folder)
protostar => html => com_digicom => emails
```
so the structure will be like this:
```sh
Joomla (root)
├── templates
|   ├── protostar (* or your default template folder)
|   |   ├── html
|   |   |   ├── com_digicom
|   |   |   |   ├── emails
|   |   |   |   |   ├── * all email files
```
***
##### Note
So now you can Override all kind of email templates or only you can change specific one if you want.
***

And you are done creating your first override of DigiCom Email template.

