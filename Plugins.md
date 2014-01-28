# Introduction
TODO

# How it works
* plugin.json
A plugin has a json configuration file in the following location:{classpath}/plugins/{pluginName}/plugin.json. The plugin.json file contains several attributes:
.* name : the name of the plugin, used on the admin page.
.* description : the description the plugin, used on the admin page.
.* version : the version of the plugin ...
.* admin : TODO some arbitrary information 
.* trigger: contains array of trigger/action pairs. This defines where in the code what action must be executed.
.* widgetClass : the fully qualified classname of the widget class for this component.

* WidgetClass
The referred widget class must implement the rd.util.widget.IWidget interface 

# List of plugins
* pageComments
* testPlugin
* ...