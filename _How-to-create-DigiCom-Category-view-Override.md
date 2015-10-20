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
We have created our first category template. now we need to change the category settings.

##### Category Settings  
> `Digicom => Categories => Uncategorised(edit) => ALTERNATIVE TEMPLATE(options at sidebar right)`

Go to your Digicom Admin `Category manager` and open/edit your category that you want to use new template. After you open the edit view: you have an option at your right side called
`ALTERNATIVE TEMPLATE`

From dropdown select your new template and you are done. now do with your override template whatever you want.