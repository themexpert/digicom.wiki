# How to extend DigiCom from core

If we go to DigiCom Admin and try to create or edit and product then we have main two tabs
```sh
1. General
2. Files Upload
```
Now for your design or presentation purpose you may want to add some more options to your product edit page and you also need to show them to your product page of your template. i'll show you how to do that. but before that you need to create a override of digicom default template. to do that follow the link

[How to create DigiCom Templates override](https://github.com/themexpert/digicom/wiki/_How-to-create-DigiCom-Templates-Override)

After you create your own template, go to that template location, you have created a sample xml file for you to quick start or to get started. find the file called
```sh
attribs.sample.xml
```
and rename it to
```sh
attribs.xml
```
**Now visit your product edit page again and see :)**
**Now you have a new tab called : `ATTRIBUTES`**

***

Let me show you what in that xml file:
```sh
<?xml version="1.0" encoding="utf-8"?>
<form>
  <fields name="attribs" label="COM_DIGICOM_PRODUCT_ATTR_TITLE">
    <fieldset name="basic" label="COM_DIGICOM_PRODUCT_ATTR_TITLE">

      <field name="sample" type="text" description="Test Desc" label="Test" />

    </fieldset>

  </fields>
</form>
```
**Please note this line : `<field name="sample" type="text" description="Test Desc" label="Test" />`**

Its example field to show you how it works. you can remove it and add your field there in Joomla! way.

`Joomla! Way` means the way Joomla! Load XML.
to know details about it please visit the [Standard_form_field_types](https://docs.joomla.org/Standard_form_field_types)