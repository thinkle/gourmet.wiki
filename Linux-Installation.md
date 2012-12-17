==Linux==
For linux users of debian-based systems (such as Debian and Ubuntu) and of RPM-based systems, there are pre-made .deb and .rpm packages that will take care of installation.
For other users, you need to install from source and make sure you have the dependencies.
The latest installation instructions will always be in the source in the README
Minimum Requirements
#  Python 2.3 (2.4 is recommended)
#  PyGTK > 2.3.9 and PyGNOME
> (Note: with pygtk > 2.5, pygnome bindings have been split up. To print, you'll need e.g. the python-gnome2-extras package as well as the the python-gnome2 package).
#  libglade
#  sqlite & Python Sqlite2 bindings
#  distutils (to install). Provided by python-dev package.
#  Python Imaging Libraries (PIL)
Extra Requirements
#  For RTF support, you will need the PyRTF library available at [[http://pyrtf.sourceforge.net/|http://pyrtf.sourceforge.net]]
#  Gnomeprint bindings, for nice python printing. This is packaged differently in different places and versions, but will likely be in something called "python-gnome" or "pygtk-extras".
Install
As root, issue
[[code]]
python setup.py install
[[code]]
That should be all you need. You can now simply issue
[[code]]
gourmet
[[code]]
from the commandline. Alternatively, use the nifty launcher installed in /usr/share/applications/
Gourmet also has commandline options, most of which should not be needed by an average user. Issuing
[[code]]
gourmet --help
[[code]]
will get you help for those options.