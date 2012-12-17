Here's the current CVS code structure:

src/lib/backends - database code
src/lib/defaults - default recipe info (localized)
src/lib/exporters (obvious)
src/lib/importers
src/lib/legacy_db - legacy support
src/lib/nutrition - nutritional info
src/lib/gtk_extras - extra GTK code (new widgets, convenience libraries, etc.)

If we adapt a plugin architecture, I could see something like the following evolving:

src/tests/ - all unit tests
src/lib/backends - database code
src/lib/defaults - default recipe info (localized)
src/lib/exporters (obvious)
src/lib/importers (obvious)
src/lib/legacy_db - legacy support
src/lib/gtk_extras - extra GTK code (new widgets, convenience libraries, etc.)
src/lib/plugins - plugin libraries -- nutrition would move into this, as would the shopping list stuff. Each plugin would be contained in its own directory, which would have a defined structure. The plugin directory should probably also include unit tests.

//My (Louis-Francis) branch has a similar structure except that I have a /src/lib/core directory for the core "modules". Also, because I use SQLAlchemy, there is no need for a backends directory, only one file is needed. Also, gtk_extras is not a common name for a Python module, we should call it gtkextras, ui or widgets. (I try to use Python Coding Style in my branch)//
