# How to build a plugin for DigiCom
We believe in Open Source Concept and we build applications for this. you are most welcome to work with Best Joomla! Digital eCommerce extension.

Lets get started.

> DigiCom support Many hooks for plugin developers. its has **Joomla Core Hooks** and **DigiCom** specialized hooks. Please visit the hooks page for a quick view at [Plugin Hooks](https://github.com/themexpert/digicom/wiki/Plugin-Hooks)

> if you like to work with DigiCom Core events then you must build a plugin with `DigiCom Group`.
Your path will be `plugins/digicom/your_plugin`

> if you like to work with `system event` or `content event` then you can make regular Joomla `system` or `content` plugin.

> to build payment plugin you must create plugin under `digicom_pay` group

## Most Important : Unique feature**
We believe in extend-ability, so we have given the plugin developer a unique access and that is:
**Plugin can through a view inside component, process tasks, pagination or output just like a component.**
so to work with digicom you don't need to make any complex solution or build a component for it. it has the option to grab plugin view as a component view and lets get things done with excellent user experience.

### Events : to hook the component view
Lets check two events of a digicom plugin
1. `onDigicomTaskDisplayView` to set the view if menu active
2. `onDigicomMainMenuItem` to hook the menu at left of digicom as a component menu.

link will be like this: `index.php?option=com_digicom&view=task&source=`**plugin_name**


check out the digicom for details. you have system plugin in our repo to check details about it.

