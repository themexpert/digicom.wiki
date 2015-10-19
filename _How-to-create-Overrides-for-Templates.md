# How to create Overrides for Templates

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
|   |   |   |   |   |   ├── ** Files under theme name (All or specific files)
```
And you are done creating your first override of DigiCom template.

> Note : if you want to change the template name and want to use your one as default, then after creating the override you need to change the digicom global settings for default template.



Joomla (root)
├── components
|   ├── com_digicom
|   |   ├── templates
|   |   |   ├── default
|   |   |   |   ├── css
|   |   |   |   ├── images
|   |   |   |   ├── style.php
|   |   |   |   ├── block.css
|   |   |   |   ├── block.js
|   |   |   |   ├── block.jpg
