Gourmet suffers from feature creep -- users frequently request new features, which seem like good ideas, but it is difficult to incorporate all the new features without having a detrimental effect on usability and stability.

The obvious solution -- made most famous by the firefox program -- is to create a plugin architecture. That would mean defining a core feature set of Gourmet and then defining "hooks" into that core that would allow plugins to add lots more functionality to the program.

A plugin architecture is in the midst of being created in the development branch. Hopefully a release will be out in the devel branch using this architecture shortly.

This page describes the plugin architecture of Gourmet. It is my assumption that the plugin architecture will develop and mature as more plugins are written. As that happens, and as new contributors join the project, my hope is that this wiki can serve as the home of documentation for future developers.

==The Plugin Architecture - the base classes==
The basic plugin architecture of Gourmet is based in two main sets of classes:

1. The base Plugin classes, defined in plugin.py. All plugins must subclass the base plugins.
2. The base Pluggable class, defined in plugin_loader.py.

Each Pluggable class accepts a certain subset of Plugin base classes as plugins. Any plugin registered with Gourmet of that class will be registered with the base class. Every feature of Gourmet that a plugin writer could want access will need to subclass Pluggable. For example, the recipe card view is a pluggable, the database masterclass is a plugin, and so on. The Pluggable classes all access plugins through the singleton MasterLoader class (plugin_gui.PluginChooser provides a dialog that users use to enable and disable plugins).

Note that each Plugin class provides a plugin to *one* aspect of Gourmet. However, what a *user* thinks of as a plugin will often comprise many different Plugin classes -- the nutrition plugin, for example, must provide different classes to plug in to the database, (DatabasePlugin), the recipe card (RecipeCardPlugin), the base exporters (BaseExporterPlugin), etc.

==What Goes Into a Plugin==
Plugins that ship with Gourmet are all in the src/lib/plugins/ directory -- inevitably the best way to learn about plugins will be to find a plugin that does something similar to what you want to do, and read the code. That said, let me give the basics here.

===The .gourmet-plugin file===
Each plugin is described in a file that ends in a .gourmet-plugin suffix. Gourmet will search the default plugin directories for files with the .gourmet-plugin suffix to learn about plugins. The .gourmet-plugin file provides the info that will be provided to the user about the plugin and provides the name of the module that will be imported to initialize the plugin. Below are the contents of key_editor.gourmet-plugin (note -- actually we create a .in file with fields marked for translation which are then fed to intltool to generate the .gourmet-plugin file with proper translations).
[[code]]
[Gourmet Plugin]
Module = key_editor
Version = 1.0
API_Version = 1.0
Name = Key Editor
Comment = Assign and edit ingredient keys (unique identifiers for ingredients, used for consolidating items on shopping lists).
Authors = Thomas M. Hinkle <thomas_hinkle@sf.net>

[[code]]
API_Version - The API_Version field is there as a precaution -- if the Gourmet plugin API develops in ways that aren't backward-compatible, we'll update that number and it will let us warn users about plugins that are no longer compatible. At present, we don't do anything with it.
Version - this is the version number for the plugin itself.
Comment - this is the sentence-or-two description the user sees of the plugin.
Name - this is the name of the plugin that the user sees
Module - this points us to our python code.

===The module===

Gourmet will import the module named in the gourmet-plugin file (it should be in the same directory). The module needs to define one variable -- the plugins variable, which is a list of plugin classes that make up this plugin. As mentioned above, what the user experiences as a plugin may actually be more than one plugin. Let me give some examples.
**key_editor**
[[code]]
plugins = [KeyEditorPlugin]
[[code]]
The key_editor module defines a plugins list with just one item -- KeyEditorPlugin. The KeyEditorPlugin class is a subclass of the ToolPlugin -- a plugin that is added to the Tools menu of the recipe card and recipe index views. In this case, the plugin simply provides a dialog that allows the user to edit ingredient keys en masse.

**nutritional information**
[[code]]
plugins = [
    data_plugin.NutritionDataPlugin,
    main_plugin.NutritionMainPlugin,
    reccard_plugin.NutritionDisplayPlugin,
    export_plugin.NutritionBaseExporterPlugin
    ]

[[code]]
Adding nutritional information to Gourmet is a much more complicated matter. The data_plugin adds tables to the Gourmet database to handle nutritional information. The recipe card plugin adds nutritional information to the recipe card display. The export plugin writes nutritional information into all exports (so that nutritional information shows up in printouts, pdfs, etc), and so on.

===The plugin classes===
The classes listed in the modules actually do all the work of being a plugin. In each case, you're subclassing one of the classes in src/lib/plugin.py, so you start by importing that base class and then creating the subclass.

The basics are as follows:
The plugin class is instantiated when the plugin is first activated.
For each pluggable the plugin plugs into, the activate() method is called with the pluggable as its argument -- this allows the plugin to access the pluggable and do things to it. This is called once per pluggable instance either when the plugin is activated by the user or when the pluggable is instantiated (if the pluggable is already turned on).

Different plugin base classes provide convenience methods to make simple plugins easier to do. For example, for a number of classes you can use UIManager's convenience to add menu items and actions simply by creating the write XML string with the menu description and creating an ActionManager with the actions described.

=Old Discussion=

**Current Gourmet Features that could become plugins**
* Recipe merger / duplicate-finder
* Nutritional information
* Shopping List Generation (?)
* Recipe import (there already is a "plugin" architecture of sorts in place for webpage imports)

**Future features that could be implemented as plugins**
* Network share (Avahi) so that recipes can be shared between different computers
* "Kitchen" mode to be able to have a laptop in the kitchen without any need to touch it during cooking. (Fullscreen view, large fonts, remote controlling (to change the recipe))
* Planner : have a calendar view where you can drag and drop recipes to plan meals.
* Allergies flagger (Just an idea..I don't have any allergy, so not sure it can be useful)
* Wine notes : seems quite common in recipe softwares.
* Drinks : just an idea
* Search feature for the pantry - see what recipes can be made from ingredients on hand
* Variations -- it would be nice to have a one-click way to create a new variation on an existing recipe. In addition, it'd be nice to have a way to display variations -- maybe at the top of a recipe card there could be a little drop-down that said "variations available" -- this could be something like the way "versions" are handled in f-spot.

**The case for and against plug-ins...**
|| //**Pro-Plug-in**// || //**Anti-Plug-in**// ||
||   ||   ||
|| Defining a plug-in interface would mean defining and documenting a clear way in for new developers with new feature ideas. It allows us to say "yes" to feature requests without creating extra clutter. || It will take enormous amounts of work to re-factor the current code into a plug-in architecture -- that's a lot of work just to set up an architecture before we've added any benefit. ||
|| Users who don't want certain advanced features can move them out of their way. || Features have already been designed to be non-intrusive and can continue to be designed with that in mind. ||
|| The work of redefining the plug-in interface will mean reworking the interface and simplifying it wherever possible. || It is much harder to design a thoughtful interface with plug-ins than without. With the current set-up, we can improve the interface by improving the layout of glade files, meaning non-programmers can help our design. With a plug-in set-up, each plug-in would modify the interface without thinking of the others, meaning it will be harder to have an overall vision for the interface. ||
|| People already want to streamline the interface -- a plug-in architecture would reproduce both what Louis-Francis and Daniel have started and mentioned on the mailing list. ||   ||


//What would it take to get developers creating plugins? Realistically speaking, are there people who would write new plugins for Gourmet?//
I don't believe that really matters. One important benefit of plugin architecture is that less-used features (or really specialized features) are not loaded by default. [lfrb]
**DEFINING A PLUGIN ARCHITECTURE**
It could be useful to take a look at how Rhythmbox, Gedit, Epiphany and EyeOfGnome do it.
**What would the core of Gourmet do?**
* Regular input of recipes
* Searching and browsing existing recipes
* Basic import/export of recipes (Save-as, Open)
**What would plugins do?**
* Shopping list generation and printing//,// would require...
** hook to add buttons to main interface and recipe card interface
** hook to add shopping category info into ingredient editing info.
** hooks to create and maintain database tables for shopping category information
** hooks to add printing / export / saving
* Nutritional information, which would require...
** hook to add nutritional tab
** create own wizards/dialogs for data editing
* Extra database capabilities plug-in which would allow for mass-updates, duplication purging, etc.
** hook into database
** create own wizards/dialogs for data editing
* Extra import/export plug-ins
** Would these follow a different architecture? (currently, you just write a new sub-class of an importer or exporter to do this).
* Super Web-importer Plug-in
** Currently, this has sub-plug-ins that add support for other items.
**What "hooks" would Gourmet need to provide?**
Gourmet should provide functions to get important interface objects :
** get_statusbar
** get_ui_manager (toolbar and menubar are modified with an UIManager)
** ...
Gourmet would also need to provide hooks into modifying the core database, obviously, for import and export.
If we allow nutritional info and planners to be added as plugins, then we also need a way for plugins to create and use new database tables.
It also seems we'll need some kind of plug-in dependencies set-up -- individual web-page plug-ins, for example, would depend on the web-plugin architecture.

=**Proposed architecture (by Tom)**=

Plugins need to register with different elements of the program. Plugins can register with all or some of the elements. We have the following...

**database_plugin**
//A database plugin would have hooks to://
- Create new tables
- Update tables based on version info
**reccard_plugin**
//A reccard plugin would have hooks to://
- Add a "tab" to the recipe card display view (overriding the whole view)
- Add a "tab" to the recipe card display view (still showing ingredients on right)
- Add a "tab" to the recipe card edit view
- Add menu items and toolbar items to the recipe card views
- Modify widget-creation/data as it goes to standard widgets (i.e. to enable timer links -- not sure how this will work) //(Dangerous -- means plugins can be in conflict)//
- Override existing widgets //(Dangerous -- means plugins can be in conflict)//

**index_plugin**
//A recipe// index plugin would have hooks to
- Add a "tab" to the recipe index view to find recipes better
- Add an "Action" that can be taken on selected recipes
- Add an item to the Toolbar

**tool_plugin**
//A// recipe tool plugin would have hooks to:
- Add an item to the Tools menu

**exporter_plugin**
Would have hooks to
- Create and register a new exporter type

**importer_plugin**
- Create and register a new importer type

Gourmet can provide base classes for each plug-in. Plugin writers simply have to subclass those plugin classes to create new plugins.

Plugins get registered in preferences. Plugins that ship with Gourmet get a simplified path (just the module name), we can also store the full name of plugins. Plugins are provided as a directory

my_plugin/icon.png
my_plugin/info.py - this defines a name and description variable
my_plugin/database_plugin.py
my_plugin/reccard_plugin.py
my_plugin/index_plugin.py

When a plugin is activated in Gourmet, we do the following imports...

import my_plugin...
Then we look for
my_plugin.database_plugin
my_plugin.reccard_plugin
etc.

===Use Cases for Tom's proposed architecture===

**Timer plugin** - Currently, a timer is provided with Gourmet. As a plugin, the timer would provide two sub-plugins, a reccard_plugin and a tools_plugin. The tools_plugin is quite simple. The reccard_plugin would interfere with the display of text fields so as to create timer links on all times.

**Shopping List Plugin** - A shopping list plug-in would need to register an index_plugin that would provide "shop this recipe" buttons. It would also provide a "reccard_plugin" that would provide "shop this recipe" functionality and (possibly) allow editing shopping options for the card (for example, we could put optional ingredient defaults in here, as well as shopping list categories for ingredients.

**Nutritional Information Plugin** - A nutritional information plug-in would need to register a recipe card plugin to add a nutritional info view. It would also register a tool_plugin for the mass editing of nutritional information.

=**Proposed architecture (in "new" branch on Launchpad)**=
(The following details are about the branch in Launchpad //- an experimental, unofficial branch of Gourmet//)
The main interface is divised :
* Right side : List of all available "views" (e.g. : All recipes, Trash, Category Deserts, Cuisine Asian).
* Left side : The main "view". It's in fact a notebook and the view list permits to swich between pages like in Rhythmbox.
** //Tom wonders: isn't mixing "Trash", "All Recipes" and Category-based browsing all together a bit confusing? Might it not make sense to have two modes or views -- something like "Browse" and "Search"//... //Also, IMO Gourmet if anything needs a simpler GUI not a more complex one, so adding an extra widget with views seems like//
Each view have the following required attributes :
* A name (internal name)
* A display name (translated with gettext)
* An icon (for the view list)
* A group (e.g. : all the categories views are in the same group "Categories")
* //Tom asks: so am I right in imagining that views are heirarchical, as follows?//
** //All recipes//
** //Category//
*** //Dessert//
*** //Entree//
*** //Salad//
** //...//
** //Trash//
* //Lfrb answers: well it can be... but I will post a screenshot really soon so you can have a better idea of what I meant//
There are three types of plugin :
* Core plugin : A core is required to run the application. The RecipePlugin is an example of CorePlugin
** //I think a "Core Plugin" is by default *not* a plugin.//
** //You're rigth, it shouldn't be called a plugin, but it will work about the same way than a plugin except that the application really need to load them to properly work. Is there a better name for that ?// [lfrb]
* Built-in plugin : A plugin that can be enabled/disabled from the preferences dialog.
When a plugin is loaded, it gets as argument the main window object. So it can also recuperate the ui_manager (to add menu item and toolbar item) and the database object. It can also add a new view with window.append_view() and will be able to interact with the statusbar.
//This makes some sense. This would be the simplest of solutions. This gives plugin developers more or less absolute power to play with the main interface. There are a couple of things it doesn't address -- like how the plugins hook into recipe cards and other windows that get created. Maybe this is all do-able with UIManager though -- we'd need the power to A) modify the main window/interface, B) modify windows/interfaces created by the main window, such as the recipe card view and C) create new windows such as the shopping list view.//
//You can do A) simply by playing with the "window" object. But I don't think it will be recommanded to play with the main interface because it's simply 3 panes (side, main, bottom). The content of the main pane can be modified with a "view". About B), it will act differently. The "core plugin" Recipe will have a signal "start-editing" (or something similar) so other plugins will be able to hook to that signal to modify the interface. There will also be a "commit-editing" and "cancel-editing" and maybe others. I'm not sure yet how a plugin will be able to modify the preferences dialog. Maybe it shouldn't and should act like in Gedit and rhythmbox (a different window to configure each plugin). As for C), it's relatively easy to create a new window, in my branch there is already two plugin example (timer and merger) that add a item to the Tools menu and open a new dialog. However, I believe the ShoppingList view should be in the main window to simplify Recipes drag'n'drop. [lfrb]//