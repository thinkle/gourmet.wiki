TODO
====

Here is a list of tasks that need to be carried out for Gourmet. Several people have started in on some of these in various ways -- the goal of course is to get patches into the project to handle things. This TODO list is an attempt to make lists of things we should do, so developers can spend time in useful ways.

It would be nice if anyone working on any of these tasks added a note to the task to say they are doing so. Developers can then subscribe to this page and we can keep track of progress and prevent duplication of effort or working at cross-purposes wherever possible.

Tasks That Definitely Should Be Done
====================================

1. **Improve Interface of Generic Webpage Importer** The generic webpage/plain text importer is AFAIK unique in the world of recipe programs, and IMO it's pretty amazingly useful. As much as programmer's want recipes to look like data, bloggers and web page writers are unlikely to adapt any one of the recipe XML formats or other structured data formats, so I think one of the best things Gourmet can do is to help users structure otherwise unstructured data. The current interface works, but it is not as nice as I would like it to be. If someone wants a unique, important design challenge, reworking this interface to make it as intuitive as possible would make this a killer feature. [Partly Done]
2. Remove cruft
 1. Eliminate large blocks of commented out code whose functionality has long been superseded with new code.
 2. Remove obsolete imports.
 3. Remove old logo images, duplicates, obsolete plugins, etc.
 4. Use pylint, pyflakes or something similar for more cleanup.
 5. Try to stick to PEP-8 conventions.
 6. Clean up files names which currently are a mixture of camelCaps and under\_scores, plus some rather obscure abbreviations.
3. Modernization
 1. Migrate to Python 3. Make sure our requirements are available not only for Linux, but at least also for Windows. Current state of some Windows dependecies:
        * PyGTK: Currently only available for Python 2.6 and 2.7
        * PyWin: Available also for Python 3.1 and 3.2.
        * PIL: Available only for 2.6 and 2.7.
 2. Migrate from PyGTK to [PyGObject](http://live.gnome.org/PyGObject) (with Introspection), and GTK+ 3. (Make sure there's a runtime available not only for Linux, but at least also for Windows). This includes:
        * Migrate our home-brewn preferences system to [GSettings](http://developer.gnome.org/gio/stable/GSettings.html) 
        * Use [GIO](http://developer.gnome.org/gio/stable/) for file system related stuff.
        * Use [libpeas](http://live.gnome.org/Libpeas) for plugins.
        * Instead of storing data in a hard-wired ~/.gourmet directory, use `glib.get_user_config_dir ()` and `glib.get_user_data_dir ()` or `glib.get_user_cache_dir ()`, respectively.
        * Use [libstarred](http://taschenorakel.de/mathias/2011/12/11/libstarred/) instead of our home-brewn starring system (particularly if it gets included into core GTK+).
4. **Build a windows version** of the latest releases and come with a regular process whereby windows version will be released shortly after or with regular releases.
 1. Currently, py2exe is not working with PyGTK which is why there haven't been any Windows releases for wuite a while. I am currently looking into pyInstaller as an alternative to py2exe. On a positive sidenote, I was able to setup the toolchain described in [Windows Installation](Windows_Installation) under Linux with Wine, and to run Gourmet that way! pyInstaller is also said to work with Wine (as opposed to py2exe). Furthermore, NSIS can be installed under Linux, so once we get pyInstaller to produce a standalone Gourmet.exe file, we might be able to produce complete Windows releases under Linux.
 2. As an alternative to NSIS, we might want to check out [WIX](http://wix.sf.net), which produces actual .msi installers that are able to do some nift things, as for example take care of upgrades etc.
5. **Build a mac version** of the latest latest releases and come with a regular process whereby windows version will be released shortly after or with regular releases.

Tasks that Probably Should Be Done
==================================

1. **Re-implement the shopping list as a plug-in**. This is the most obvious feature that gets in the way of users who don't want it, since things like "shopping list category" in the ingredient list are just confusing if you're not using the feature. [Sort of done -- we've removed categories from the standard interface which helps a lot]
2. Get rid of hacks
 1. Can we make the defaults module more elegant, eg by using [inflect.py](http://pypi.python.org/pypi/inflect) and better integrating gettext-based translations?

Proposed Tasks (Vaporware, etc.)
================================

1. Allow users to search recipes based on ingredients in a "pantry" (i.e. what can I make with what I have). (That's [issue #106](https://github.com/thinkle/gourmet/issues/106).)
2. Network based recipes database: you can share recipes with other users on your LAN (office, shared houses etc). (That's [issue #39](https://github.com/thinkle/gourmet/issues/39).)
 1. Maybe via [U1DB](http://launchpad.net/u1db/), in a similar fashion as data is (going to be) synced under Ubuntu? See my [question](https://groups.google.com/forum/?fromgroups=#!topic/sqlalchemy/2sqjdlTQTJk) at the SQLAlchemy mailing list.