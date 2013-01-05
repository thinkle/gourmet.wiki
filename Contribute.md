If you'd like to contribute, it's best to follow established GitHub practices by forking the repository, picking an [issue](https://github.com/thinkle/gourmet/issues) to work on, posting a little comment expressing your intent to make sure nobody else is already working on it, hacking on the code, and when ready, pushing to your forked repo, and filing a pull request.

We'd kindly ask you to stick to a _one issue = one commit = one pull request_ policy whenever possible, with an expressive commit message mentioning the issue it's supposed to fix on the last line (like so: "Fixes #123."). (That way, the corresponding issue gets fixed automatically when merging the commit.)

Our introductory material to the source code is currently rather sparse, but you still might want to check out the [Development](Development) and [Installation](Installation) wiki articles for starters.

Currently, our most pressing issues are:
* [Release a Windows version](https://github.com/thinkle/gourmet/issues/76). We're having problems with (py)Gtk and py2exe, so if you have some experience in that field or just want to give this a shot, go ahead! There might be some evidence online that version 2.24 of the [PyGTK](http://www.pygtk.org/) all-in-one installer is more problematic in this context than 2.22.
* Fix [issue #678](https://github.com/thinkle/gourmet/issues/678).
* Enable MySQL support. See [issue #39](https://github.com/thinkle/gourmet/issues/39) and http://blog.henrygis.com/2011/02/setting-up-gourmet-recipe-manager-part.html
* Clean up build chain: our use of setup.py is currently a bit chaotic. We invoke distutils the right way (i.e. subclassing distutils.core.Command etc. in tools/gourmet_distutils.py), but then, we're e.g. running intltool-merge on every invocation of setup.py. Better only exectute intltool-merge as part of a setup.py command l build_plugins (as is already the case for build_desktop).
Also, we should merge setup_win.py into setup.py (once we can produce a functional Windows installer again, that is!) Finally, desktop files etc. shouldn't be installed under Windows. For simplification of setup.py, we should probably check out [python-distutils-extra](https://launchpad.net/python-distutils-extra) which might also allow us to drop tools/gourmet_distutils.py.
* Code cleanup. 
 * Parts of Gourmet's source code are about ten years old, and technologies have evolved since development started. Hence, there are some things that were implemented differently back then and could be greatly simplified by using modern technologies available in the present-day versions of the toolkits used by Gourmet (such as Gtk components as in [gourmet/gtk_extras/dialog_extras.py](../blob/master/gourmet/gtk_extras/dialog_extras.py), database backends, etc).
 * Also, there are still large portions of commented-out code where something already got replaced by something else, 
 * or python modules that aren't actually imported anywhere else anymore (example: [3daaba2db](../commit/3daaba2dbb865272cb5b1b96d14eca3fe5deeaf7)). 
 * Use pyflakes, pylint or pychecker etc. to detect unnecessary imports etc. I find it _very_ useful to use e.g. the Eclipse IDE with PyDev which features inline pylint checks!
* We could also use some more documentation, both for users and for developers (i.e. by adding comments to the source code).
* We'd like to turn our current [web page](http://thinkle.github.com/gourmet/) into an actual web _site_. It should retain most of the current visual elements (icon, color scheme, Lobster font) but use [Jekyll](https://help.github.com/articles/using-jekyll-with-pages) to provide a news blog into which we'll then feed our old news items back from sourceforge times, and that we're going to use for future announcements (e.g. for releases). To work on the web site, just fork our repo and check out the gh-pages branch.

We also have a [TODO](TODO) list, but it's rather outdated and needs some cleanup itself.

Stay tuned for updates of this wiki page, as there's more to come!