To create the fink package, you need to create a gourmet.info file containing the following:
[[code]]
Package: gourmet
Version: 0.13.6
Revision: 1
Source: mirror:sourceforge:grecipe-manager/%n-%v.tar.gz
Maintainer: Tom Hinkle <thomas_hinkle@sf.net>
HomePage: http://grecipe-manager.sf.net
License: GPL
Description: Recipe organizer and shopping list generator
Depends: pygtk2-gtk-py24,pygobject2-py24,  pil-py24, pysqlite2-py24, reportlab-py24
Source-MD5: 19d2b14049fe54fe4d8e55293f77fdb4
CompileScript: echo no compiling necessary - installing to %i
InstallScript: <<
python2.4 setup.py install --root=%i --prefix=
<<
[[code]]
If you're on a mac, be careful copying the above, as fink will complain about mac style linebreaks (which is what copied by default from my browser when I copied similar lines from a tutorial).

You then want to save that file into the following location:
/sw/fink/dists/local/main/finkinfo/gourmet.info

Now, you can run:
[[code]]
$ fink validate
$ fink fetch gourmet
...
$ fink -m --build-as-nobody rebuild gourmet
...
Reading Package Lists... Done
Building Dependency Tree... Done
$
[[code]]
Now you can install gourmet and run it to make sure it worked!
[[code]]
$ fink install gourmet
...
Setting up gourmet (0.13.6-1) ...
$ gourmet
Loading  gnomeprint  failed: trying  win
Loading  win  failed: trying  lpr
No gnome player
No windows player
Player is  gourmet.sound.Player
...

[[code]]

Further resources:
http://finkproject.org/doc/packaging/index.php
http://finkproject.org/doc/quick-start-pkg/index.php