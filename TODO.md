== TODO ==

Here is a list of tasks that need to be carried out for Gourmet. Several people have started in on some of these in various ways -- the goal of course is to get patches into the project to handle things. This TODO list is an attempt to make lists of things we should do, so developers can spend time in useful ways.

It would be nice if anyone working on any of these tasks added a note to the task to say they are doing so. Developers can then subscribe to this page and we can keep track of progress and prevent duplication of effort or working at cross-purposes wherever possible.

== Tasks in the middle of being done ==
# '''Move to plugin based system'''
## Reimplement all importers as plugins [Done]
## Reimplement all exporters as plugins [Done]
## Reimplement printers as plugins ([[Printer Plugin Design]])
# Reimplement thread management using simpler system (let GourmetFauxThreads die!)
## threadManager.py has been created and a first test of the system using importers is underway [Done]
## Next step: Migrating exporters to use the new threadManager [Partly done]
# '''Code Cleanup.''' Alas, Gourmet has a mixture of different python coding conventions. At a very minimum, all code should meet python guidelines, which is to say [Mostly done]
## class names should be capitalized '''[Done]'''
## all module names should be not be capitalized. [DONE]
## Currently, there's a mixture of camelCaps and under_scores used -- I would prefer we go to all under_score method names for clarity's sake. [Done]
# Modernization
## Migrate from (lib)glade to gtk.Builder, drop glade dependencies, depend on gtk+ >= 2.22 (eg in Debian/Ubuntu package). Work in Progress, see gtkbuilder branch [mostly done]

== Tasks That Definitely Should Be Done ==

# Make shopping list to use new UIManager based Go menu [DONE]
# Migrate to new gtk printing interface (after gtk 2.10, there is a cross-platform, easier to use, better-maintained printing interface). We should migrate to this interface, and ideally offer some font and layout choices to users, copying the design used for the PDF exporter. [DONE]
# '''Improve Interface of Generic Webpage Importer''' The generic webpage/plain text importer is AFAIK unique in the world of recipe programs, and IMO it's pretty amazingly useful. As much as programmer's want recipes to look like data, bloggers and web page writers are unlikely to adapt any one of the recipe XML formats or other structured data formats, so I think one of the best things Gourmet can do is to help users structure otherwise unstructured data. The current interface works, but it is not as nice as I would like it to be. If someone wants a unique, important design challenge, reworking this interface to make it as intuitive as possible would make this a killer feature. [Partly Done]
# '''Improve ingredient-entry interface''' The ingredient entry screen remains a bit overwhelming visually (too many controls, etc). IMO, the basic idea that you can type in an ingredient and hit return is sacrosanct, so I really don't want to go to a simplified ingredient interface such as the one used in http://www.recipemanager.org/ as I believe it makes entering ingredients so tedious as to be nearly impossible (my standard is whether I can type quickly out of a cookbook or magazine -- the tedious ingredient entry on most recipe programs was one of my initial inspirations for writing Gourmet). Also, to the extent that people do more and more importing from the web (see 3), we want an ingredient entry interface that does a good job letting you tweak computer-guessed unit/ingredient divisions etc. This involves playing with reccard.py [DONE]
# Remove cruft
## Eliminate large blocks of commented out code whose functionality has long been superseded with new code.
## Remove obsolete imports.
## Remove old logo images, duplicates, obsolete plugins, etc.
## Use pyflakes or something similar for more cleanup.
# Modernization
## Migrate to Python 3.
## Migrate from PyGTK to [http://live.gnome.org/PyGObject PyGObject] (with Introspection), and GTK+ 3 (and maybe plugins to [http://live.gnome.org/Libpeas libpeas]). (Make sure there's a runtime available not only for Linux, but at least also for Windows).
# '''Build a windows version''' of the latest releases and come with a regular process whereby windows version will be released shortly after or with regular releases.
## Currently, py2exe is not working with PyGTK which is why there haven't been any Windows releases for wuite a while. I am currently looking into pyInstaller as an alternative to py2exe. On a positive sidenote, I was able to setup the toolchain described in [[Windows Installation]] under Linux with Wine, and to run Gourmet that way! pyInstaller is also said to work with Wine (as opposed to py2exe). Furthermore, NSIS can bei installed under Linux, so once i got pyInstaller to produce a standalone Gourmet.exe file, we might be able to produce complete Windows releases under Linux. --[[User:Enfant terrible|Enfant terrible]] 22:10, 29 December 2011 (UTC)
## As an alternative to NSIS, we might want to check out [http://wix.sf.net WIX], which produces actual .msi installers that are able to do some nift things, as for example take care of upgrades etc.
# '''Build a mac version''' of the latest latest releases and come with a regular process whereby windows version will be released shortly after or with regular releases.

== Tasks that Probably Should Be Done ==

# '''Re-implement the shopping list as a plug-in'''. This is the most obvious feature that gets in the way of users who don't want it, since things like "shopping list category" in the ingredient list are just confusing if you're not using the feature. [Sort of done -- we've removed categories from the standard interface which helps a lot]
# Get rid of hacks
## Can we really not replace create_manifest.py by MANIFEST.in?
## Can we make the defaults module more elegant, eg by using [http://pypi.python.org/pypi/inflect inflect.py] and better integrating gettext-based translations?

== Proposed Tasks (Vaporware, etc.) ==

# Allow users to search recipes based on ingredients in a "pantry" (i.e. what can I make with what I have).
# Network based recipes database: you can share recipes with other users on your LAN (office, shared houses etc)
## Maybe via [http://launchpad.net/u1db/ U1DB], in a similar fashion as data is (going to be) synced under Ubuntu?

== Completed Tasks ==
# Rework database backend [DONE!]. The functionality of rdatabase, sqlite_db, and sql_db should be reimplemented using SQLAlchemy. ''Tom has committed this to CVS -- we now use SQLAlchemy as our backend'' -- Tom

# '''Define and implement a plug-in architecture'''. This should be hashed out at [[Plugins]] before being implemented. Louis has started an experimental version of this, but we'll probably need to largely start over to do this in earnest. [DONE]

## '''Re-implement the timer as a plug-in'''. This feature IMO does not get in user's way as much, so it's not as necessary to plug-in-afy it. However, it would be a good test of our plug-in architecture, as it require both a small change (adding a timer to the Tools menu) and a bigger change (so all plain-text times show up as "links" in the instructions and notes or a recipe card). [DONE]

## '''Set up framework for reimplementing exporters as plugins''' [DONE]
## '''Set up framework for reimplementing importers as plugins''' [DONE]
## '''Reimplement key editor as plugin''' [DONE]
## '''Reimplement duplicate finder as plugin'''[DONE]

# ''' Use UIManager''' Use UIManager for menus and toolbars -- this will make plugins much easier to implement and make the interface easier to redesign'''
## '''Redesign Recindex to use UIManager''' (Done for main interface in CVS) [DONE]
## '''Redesign recipe card to user UIManager''' (Done)**
### While at it, break down recipe card class into clearer, smaller classes [DONE]
#### 1 class for recipe card display
#### 1 mother-class for recipe editor
#### 1 class for each notebook page of the recipe editor