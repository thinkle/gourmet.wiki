TODO
====

Here is a list of tasks that need to be carried out for Gourmet. Several people have started in on some of these in various ways -- the goal of course is to get patches into the project to handle things. This TODO list is an attempt to make lists of things we should do, so developers can spend time in useful ways.

It would be nice if anyone working on any of these tasks added a note to the task to say they are doing so. Developers can then subscribe to this page and we can keep track of progress and prevent duplication of effort or working at cross-purposes wherever possible.

Tasks That Definitely Should Be Done
====================================

1. **Improve Interface of Generic Webpage Importer** That's issue #700.
2. Modernization: see [issues with label modernization](https://github.com/thinkle/gourmet/issues?labels=modernization&page=1&state=open).
3. **Build a mac version** of the latest latest releases and come with a regular process whereby windows version will be released shortly after or with regular releases.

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