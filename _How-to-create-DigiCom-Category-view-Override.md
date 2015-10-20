# How to create DigiCom Category view Override
if you don't know how to override DigiCom site template then you should follow the links below.

[How to create DigiCom Templates override](https://github.com/themexpert/digicom/wiki/_How-to-create-DigiCom-Templates-Override)
 
After you have read the previous link you know how to override default DigiCom site template. Now you need to understand some important thing for category.
> A Category only belongs to Its own listing and items view under the category. so when you override a category view it will only override <br> 1. Category view (listing) <br>2. Product details view (All items under that category)

So now we will create a template for a specific category. and that template will contain these files
```sh
extensions (category template name)
├── category.php
├── category_item.php
├── product.php
├── product_bundle.php
``` 

finally our structure will be like these
```sh
Joomla (root)
├── templates
|   ├── protostar (* or your default template folder)
|   |   ├── html
|   |   |   ├── com_digicom
|   |   |   |   ├── templates
|   |   |   |   |   ├── default (theme name , it can be different)
|   |   |   |   |   |   ├── ** Files under theme (All or specific)
|   |   |   |   |   ├── extensions (category template name)
|   |   |   |   |   |   ├── ** Files under theme (4 files, see previous structure)
```

And you are done creating your first override of DigiCom template.

> Note : if you want to change the template name and want to use your one as default, then after creating the override you need to change the digicom global settings for default template. Go to Admin and Digicom Dashboard and change settings : 
> `Digicom => Options => Configuration => Theme => Template`

##### Common Template structure in details
```sh
Joomla (root)
├── components
|   ├── com_digicom
|   |   ├── templates
|   |   |   ├── default
|   |   |   |   ├── css
|   |   |   |   |   ├── style.css
|   |   |   |   |   ├── index.html
|   |   |   |   ├── images
|   |   |   |   |   ├── featured-badge.png
|   |   |   |   |   ├── index.html
|   |   |   |   ├── js
|   |   |   |   |   ├── script.sample.js
|   |   |   |   |   ├── index.html
|   |   |   |   ├── less
|   |   |   |   |   ├── style.less
|   |   |   |   |   ├── index.html
|   |   |   |   ├── gulpfile.js
|   |   |   |   ├── package.json
|   |   |   |   ├── index.html
|   |   |   |   ├── theme files (*.php)
```