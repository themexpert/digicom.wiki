# How to create DigiCom Templates Override

First you need to understand the way DigiCom Templating works. Let me show you the template location and folder structure for default settings. 
```sh
Joomla (root)
├── components
|   ├── com_digicom
|   |   ├── templates
|   |   |   ├── default (theme name)
|   |   |   |   ├── ** All Files under default theme
```

So to override the `default` template you need to copy the `default` template folder and its content to
```sh
Joomla (root)
├── templates
|   ├── protostar (* or your default template folder)
|   |   ├── html
|   |   |   ├── com_digicom
|   |   |   |   ├── templates
|   |   |   |   |   ├── default (theme name , it can be different)
|   |   |   |   |   |   ├── ** Files under theme (All or specific)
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