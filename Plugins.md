# Introduction
TODO

# Required implementation
* plugin.json
A plugin has a json configuration file in the following location:`{classpath}/plugins/{pluginName}/plugin.json`. The plugin.json file contains several attributes:
..* name : the name of the plugin, used on the admin page.
..* description : the description the plugin, used on the admin page.
..* version : the version of the plugin ...
..* admin : TODO some arbitrary information 
..* trigger: contains array of trigger/action pairs. This defines where in the code what action must be executed.
..* widgetClass : the fully qualified classname of the widget class for this component.

* WidgetClass

note: I put all the plugin widget classes in the package _rd.util.widget.plugin_. Allthough this is not a requirement I strongly recommend following this "convention".

The referred widget class must implement the `rd.util.widget.IWidget` interface 

# How it works

Page content is basically a String. This is parsed by the _rd.util.widget.parser.ContentParser_.
This parser looks for references of a plugin with arguments and then initializes the corresponding widget with those arguments.
For instance the putting the string _`[[jCMS:testPlugin{"title":"bla bla titel", "divContent":"div contents"}]]`_ in the page content indicates that the testPlugin must be initialized with the corresponding title and divcontent attributes. 
Also the javascript and css files defined in the corresponding Widget class are added to the page header.
This css files allows for specific styles for your plugin, the js file can for instance enable ajax behaviour for your plugin. TODO in case you want to use ajax ... how to go about adding the server part?? See pageComments plugin for information.


# List of plugins
* pageComments
* testPlugin
* ...