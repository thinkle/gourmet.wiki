TODO
====

Here is a list of tasks that need to be carried out for Gourmet. Several people have started in on some of these in various ways -- the goal of course is to get patches into the project to handle things. This TODO list is an attempt to make lists of things we should do, so developers can spend time in useful ways.

It would be nice if anyone working on any of these tasks added a note to the task to say they are doing so. Developers can then subscribe to this page and we can keep track of progress and prevent duplication of effort or working at cross-purposes wherever possible.

Tasks in the middle of being done
=================================

1. **Move to plugin based system**
 1. Reimplement all importers as plugins [Done]
 2. Reimplement all exporters as plugins [Done]
 3. Reimplement printers as plugins ([Printer Plugin Design](Printer_Plugin_Design))
2. Reimplement thread management using simpler system (let GourmetFauxThreads die!)
 1. threadManager.py has been created and a first test of the system using importers is underway [Done]
 2. Next step: Migrating exporters to use the new threadManager [Partly done]
3. **Code Cleanup.** Alas, Gourmet has a mixture of different python coding conventions. At a very minimum, all code should meet python guidelines, which is to say [Mostly done]
 1. class names should be capitalized **[Done]**
 2. all module names should be not be capitalized. [DONE]
 3. Currently, there's a mixture of camelCaps and under\_scores used -- I would prefer we go to all under\_score method names for clarity's sake. [Done]
4. Modernization
 1. Migrate from (lib)glade to gtk.Builder, drop glade dependencies, depend on gtk+ >= 2.22 (eg in Debian/Ubuntu package). Work in Progress, see gtkbuilder branch [mostly done]

Tasks That Definitely Should Be Done
====================================

1. Make shopping list use new UIManager based Go menu [DONE]
2. Migrate to new gtk printing interface (after gtk 2.10, there is a cross-platform, easier to use, better-maintained printing interface). We should migrate to this interface, and ideally offer some font and layout choices to users, copying the design used for the PDF exporter. [DONE]
3. **Improve Interface of Generic Webpage Importer** The generic webpage/plain text importer is AFAIK unique in the world of recipe programs, and IMO it's pretty amazingly useful. As much as programmer's want recipes to look like data, bloggers and web page writers are unlikely to adapt any one of the recipe XML formats or other structured data formats, so I think one of the best things Gourmet can do is to help users structure otherwise unstructured data. The current interface works, but it is not as nice as I would like it to be. If someone wants a unique, important design challenge, reworking this interface to make it as intuitive as possible would make this a killer feature. [Partly Done]
4. **Improve ingredient-entry interface** The ingredient entry screen remains a bit overwhelming visually (too many controls, etc). IMO, the basic idea that you can type in an ingredient and hit return is sacrosanct, so I really don't want to go to a simplified ingredient interface such as the one used in http://www.recipemanager.org/ as I believe it makes entering ingredients so tedious as to be nearly impossible (my standard is whether I can type quickly out of a cookbook or magazine -- the tedious ingredient entry on most recipe programs was one of my initial inspirations for writing Gourmet). Also, to the extent that people do more and more importing from the web (see 3), we want an ingredient entry interface that does a good job letting you tweak computer-guessed unit/ingredient divisions etc. This involves playing with reccard.py [DONE]
5. Remove cruft
 1. Eliminate large blocks of commented out code whose functionality has long been superseded with new code.
 2. Remove obsolete imports.
 3. Remove old logo images, duplicates, obsolete plugins, etc.
 4. Use pyflakes or something similar for more cleanup.
6. Modernization
 1. Migrate to Python 3.
 2. Migrate from PyGTK to [PyGObject](http://live.gnome.org/PyGObject) (with Introspection), and GTK+ 3 (and maybe plugins to [libpeas](http://live.gnome.org/Libpeas)). (Make sure there's a runtime available not only for Linux, but at least also for Windows).
7. **Build a windows version** of the latest releases and come with a regular process whereby windows version will be released shortly after or with regular releases.
 1. Currently, py2exe is not working with PyGTK which is why there haven't been any Windows releases for wuite a while. I am currently looking into pyInstaller as an alternative to py2exe. On a positive sidenote, I was able to setup the toolchain described in [Windows Installation](Windows_Installation) under Linux with Wine, and to run Gourmet that way! pyInstaller is also said to work with Wine (as opposed to py2exe). Furthermore, NSIS can bei installed under Linux, so once i got pyInstaller to produce a standalone Gourmet.exe file, we might be able to produce complete Windows releases under Linux. --[ockham](https://github.com/ockham) 22:10, 29 December 2011 (UTC)
 2. As an alternative to NSIS, we might want to check out [WIX](http://wix.sf.net), which produces actual .msi installers that are able to do some nift things, as for example take care of upgrades etc.
8. **Build a mac version** of the latest latest releases and come with a regular process whereby windows version will be released shortly after or with regular releases.

Tasks that Probably Should Be Done
==================================

1. **Re-implement the shopping list as a plug-in**. This is the most obvious feature that gets in the way of users who don't want it, since things like "shopping list category" in the ingredient list are just confusing if you're not using the feature. [Sort of done -- we've removed categories from the standard interface which helps a lot]
2. Get rid of hacks
 1. Can we really not replace create_manifest.py by MANIFEST.in?
 2. Can we make the defaults module more elegant, eg by using [inflect.py](http://pypi.python.org/pypi/inflect) and better integrating gettext-based translations?

Proposed Tasks (Vaporware, etc.)
================================

1. Allow users to search recipes based on ingredients in a "pantry" (i.e. what can I make with what I have). (That's [issue #106](https://github.com/thinkle/gourmet/issues/106).)
2. Network based recipes database: you can share recipes with other users on your LAN (office, shared houses etc). (That's [issue #39](https://github.com/thinkle/gourmet/issues/39).)
 1. Maybe via [U1DB](http://launchpad.net/u1db/), in a similar fashion as data is (going to be) synced under Ubuntu?

Completed Tasks
===============
1. Rework database backend [DONE!]. The functionality of rdatabase, sqlite\_db, and sql\_db should be reimplemented using SQLAlchemy. ''Tom has committed this to CVS -- we now use SQLAlchemy as our backend'' -- Tom

2. **Define and implement a plug-in architecture**. This should be hashed out at [[Plugins]] before being implemented. Louis has started an experimental version of this, but we'll probably need to largely start over to do this in earnest. [DONE]

 1. **Re-implement the timer as a plug-in**. This feature IMO does not get in user's way as much, so it's not as necessary to plug-in-afy it. However, it would be a good test of our plug-in architecture, as it require both a small change (adding a timer to the Tools menu) and a bigger change (so all plain-text times show up as "links" in the instructions and notes or a recipe card). [DONE]

 2. **Set up framework for reimplementing exporters as plugins** [DONE]
 3. **Set up framework for reimplementing importers as plugins** [DONE]
 4. **Reimplement key editor as plugin** [DONE]
 5. **Reimplement duplicate finder as plugin**[DONE]

3. ** Use UIManager** Use UIManager for menus and toolbars -- this will make plugins much easier to implement and make the interface easier to redesign**
 1. **Redesign Recindex to use UIManager** (Done for main interface in CVS) [DONE]
 2. **Redesign recipe card to user UIManager** (Done)**
   1. While at it, break down recipe card class into clearer, smaller classes [DONE]
     1. class for recipe card display
     2. mother-class for recipe editor
     3. class for each notebook page of the recipe editor
