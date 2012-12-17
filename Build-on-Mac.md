The following page on installing gramps (another pygtk app) got me started -- it may help if you have questions about anything that follows.
http://developers.gramps-project.org/tiki-index.php?page=Mac+OS+X+X11

That page gives basic instructions -- one thing I didn't see right away is that you need to activate the unstable packages from fink in order to get the latest pygtk packages (otherwise all it has is gtk1 stuff -- ugh). To do this, I used the FinkCommander preferences dialog -- I couldn't figure out what the equivalent of /etc/apt/sources.list was on the mac/fink set up.

In order to get Gourmet running on Mac OS X, I had to install the following with fink (using fink -b install PACKAGE)

I used python2.4 for all of these because python2.5 packages were not available for pygtk via fink. You can presumably do the equivalent with py25 replacing py24 without any trouble. It's possible it would work with py23, but I wouldn't try it.

* pysqlite2-py24
* reportlab-py24
* pygtk2-gtk-py24
* pygobject2-py24

After doing this, I tested pygtk with the following... quartz-wm launches an X window manager. The python code is just to test the pygtk installation.
[[code]]
$ quartz-wm&
$ python2.4
>>> import gtk
>>> w = gtk.Window()
>>> w.add(gtk.Label("Hello World"))
>>> w.show_all()
>>> gtk.main()
[[code]]
If it all works, you should see a window appear with the text "Hello World". To exit, hit Control-C or Open-Apple-Period to interrupt the mainloop. Then you can type "Control-D" to exit python.

Finally, we need PIL, which should be installable as

* pil-py24

However, as of my attempt, out-of-the-box PIL did not have proper PNG support. Since Gourmet uses PNG as the format for it's icons, this is a problem. The problem can be remedied by building and installing zlib by hand. First download zlib from sourceforge here: http://sourceforge.net/project/showfiles.php?group_id=5624&package_id=14274&release_id=343023

Then, build using the following steps (this assumes you have the Apple Developer Kit installed, which provides all the basic tools, such as a C compiler...)

[[code]]
**$** **tar -jxf zlib-1.2.3.tar.bz2**
**$ cd zlib-1.2.3**
**$ ./configure --prefix=/sw**
Checking for gcc...
Building static library libz.a version 1.2.3 with gcc.
Checking for unistd.h... Yes.
Checking whether to use vs[n]printf() or s[n]printf()... using vs[n]printf()
Checking for vsnprintf() in stdio.h... Yes.
Checking for return value of vsnprintf()... Yes.
Checking for errno.h... Yes.
Checking for mmap support... Yes.
**$ make**
gcc -O3 -DUSE_MMAP   -c -o example.o example.c
gcc -O3 -DUSE_MMAP   -c -o adler32.o adler32.c
gcc -O3 -DUSE_MMAP   -c -o compress.o compress.c
gcc -O3 -DUSE_MMAP   -c -o crc32.o crc32.c
gcc -O3 -DUSE_MMAP   -c -o gzio.o gzio.c
gcc -O3 -DUSE_MMAP   -c -o uncompr.o uncompr.c
gcc -O3 -DUSE_MMAP   -c -o deflate.o deflate.c
gcc -O3 -DUSE_MMAP   -c -o trees.o trees.c
gcc -O3 -DUSE_MMAP   -c -o zutil.o zutil.c
gcc -O3 -DUSE_MMAP   -c -o inflate.o inflate.c
gcc -O3 -DUSE_MMAP   -c -o infback.o infback.c
gcc -O3 -DUSE_MMAP   -c -o inftrees.o inftrees.c
gcc -O3 -DUSE_MMAP   -c -o inffast.o inffast.c
ar rc libz.a adler32.o compress.o crc32.o gzio.o uncompr.o deflate.o trees.o zutil.o inflate.o infback.o inftrees.o inffast.o
gcc -O3 -DUSE_MMAP -o example example.o -L. libz.a
gcc -O3 -DUSE_MMAP   -c -o minigzip.o minigzip.c
gcc -O3 -DUSE_MMAP -o minigzip minigzip.o -L. libz.a
**$ sudo make install**
cp zlib.h zconf.h /sw//include
chmod 644 /sw//include/zlib.h /sw//include/zconf.h
cp libz.a /sw//lib
cd /sw//lib; chmod 755 libz.a
cd /sw//lib; if test -f libz.1.2.3.dylib; then \
  rm -f libz.dylib libz.1.dylib; \
  ln -s libz.1.2.3.dylib libz.dylib; \
  ln -s libz.1.2.3.dylib libz.1.dylib; \
  (ldconfig || true)  >/dev/null 2>&1; \
fi
cp zlib.3 /sw//share/man/man3
chmod 644 /sw//share/man/man3/zlib.3


[[code]]
Now, we can rebuild PIL with the following:

$ fink rebuild pil-py24
[[code]]
$ fink rebuild pil-py24
[[code]]

There will be a lot of output -- we'll want to check for the following:
[[code]]
--------------------------------------------------------------------
PIL 1.1.5 BUILD SUMMARY
--------------------------------------------------------------------
version       1.1.5
platform      darwin 2.4.3 (#1, Aug  8 2007, 17:35:41)
              [GCC 4.0.1 (Apple Computer, Inc. build 5250)]
--------------------------------------------------------------------
--- TKINTER support ok
--- JPEG support ok
--- ZLIB (PNG/ZIP) support ok
*** FREETYPE2 support not available
--------------------------------------------------------------------
[[code]]
As long as it says "ZLIB (PNG/ZIP) support ok", we should be good to go.

Now, check out the Gourmet source using cvs as described [[http://sourceforge.net/cvs/?group_id=108118|here]].

Finally, do the following to install:

$ sudo python2.4 setup.py install

And to run...
$ gourmet

This works!!! There are still OSX specific bugs of course, but I'll start working those out now that I have a working installation.