For Users
=========

In Windows, all you need to do to run gourmet is to get the latest executable installer from this [Launchpad page](https://launchpad.net/gourmet/+download), and install Gourmet, just like any other application. Make sure to get the "full_gtkglade" installer, unless you really know what you are doing. **Please note that at present the Windows release is several releases behind the latest version. We are working on [issue #76](../issues/76) and hope to soon release version 0.16.1 to solve this problem.**

The latest windows installer (as of 2011-12-29) is: [0.15.4-alpha](https://launchpad.net/gourmet/main/0.15.4/+download/gourmet-0.15.4-alpha-full_gtkglade-2.12.9.exe)

For Developers
==============

With most developers primarily on Linux, the Gourmet project is currently understaffed in the Windows department. Several things changed since the latest Windows release, so the instructions might not be entirely up-to-date for recent versions of Gourmet. If you would like to get involved in Gourmet on Windows, which would be highly appreciated, the best way to start would probably be to get the Gourmet Git master branch and follow the instructions here.

Required Packages
-----------------
To run Gourmet from source on Windows takes a bit of doing, since Windows does not come with a lot of development tools by default. So first, you will need to download and install a few open-source development packages. Most of them are just usual *.msi or *.exe installers which should be easy to install; in the more complicated cases, installation instructions are given below. Also note that those packages are in unix-style zip formats (.gz, .tar.gz), and may not be supported by WinZip. If you are having trouble extracting/decompressing those, get [7-Zip](http://sourceforge.net/projects/sevenzip/) - an excellent open source compression utility that supports multiple formats.

### Required:

* [Python](http://www.python.org/)
 * Version 2.7 is good. Earlier versions will likely work. Python 3 will not work.
* [PyGTK all-in-one installer](http://ftp.gnome.org/pub/GNOME/binaries/win32/pygtk/)
 * This all-in-one installer includes the GTK runtime, PyGTK, PyGObject, and PyCairo (which you have to select all for installation), among other things (like "Language Tools", including intltool, which is required for regenerating localization). Make sure to get the installer for the latest GTK version of the 2.24.* series, and of course for your python version.
* [PyWin32](http://starship.python.net/crew/mhammond/win32/Downloads.html)
 * Python Win32 Extensions. Download the latest installer for your python version.
* [Python Imaging Library (PIL)](http://www.pythonware.com/products/pil/index.htm)
 * This allows image processing by python. Get the latest windows package, make sure you get one for your python version.
* [SQLAlchemy](http://www.sqlalchemy.org/download.html)
 * This is the database backend Gourmet has been using since version 0.14.0. Download the latest .tar.gz file and unzip it. Open a command prompt (on Windows Vista and later: with administrator privileges, i.e. by right-clicking on the command prompt icon and picking "Run as Administrator"). Change into the SQLAlchemy directory and run
<pre>python setup.py install</pre>
* [elib.intl](http://github.com/dieterv/elib.intl/)
 * This python module is required for translation of all strings to work under Windows. On the website, click on the little "ZIP" (or just click [here](http://github.com/dieterv/elib.intl/zipball/master)) button to download a zipped archive containing the module. Unzip it, and install it like SQLAlchemy.
* [setuptools](https://pypi.python.org/pypi/setuptools#files)
 * The only purpose you need setuptools for is installation of python-distutils-extra. Make sure to get the latest Windows installer (*.exe) for your python version.
* [python-distutils-extra](https://launchpad.net/python-distutils-extra/)
 * These are required for setup, particularly for comfortable building of localization files. Get the latest version (.tar.gz file, big green button on the right hand side of that web page), unzip, and install like SQLAlchemy.

### Optional:

* [PyRTF](http://sourceforge.net/projects/pyrtf/)
 * This is to support RTF (rich text format) export by Gourmet. Get the latest version. Download the source package (in tar.gz format), extract, and follow instructions to install.
* [Reportlab](http://www.reportlab.org/)
 * This allows PDF output from python, which is also used for printing on Windows. Installation works the same way as for SQLAlchemy (see above). 
* [IPython](http://ipython.org/download.html)
 * IPython is needed for the Interactive Python Console plugin. Get the binary Windows installer for Python 2.
* [PyEnchant](http://pypi.python.org/packages/any/p/pyenchant/) and PyGTKSpell
 * Both PyEnchant and PyGTKSpell are needed for the spell checking plugin. Unfortunately, windows binaries for PyGTKSpell don't seem to be available at the time of this writing.
* [Perl](http://strawberryperl.com/)
 * You need Perl in order to be able to run intltool.
* [Beautiful Soup 3](http://www.crummy.com/software/BeautifulSoup/#Download)
 * Beautiful Soup is required for the web importer plugin. Get the latest version from the 3.x series, unzip, and install like SQLAlchemy.
* [Metakit](http://www.equi4.com/metakit.html)
 * This is the old database backend for gourmet. New versions will need to compile this in if they want to provide upgrade support for old versions of Gourmet. (Otherwise, the installer should probably present a warning telling users to export recipes before updating or something like that.) You want to download both metakit.py, as well as Mk4py.dll.gz. (You can find them in the [download directory](http://www.equi4.com/pub/mk/).) Unzip Mk4py.dll.gz to extract the DLL file, then place both of these files into C:\Python27\Lib\site-packages (where C:\Python27 is the default python installation directory. If you installed python somewhere else, use your python install directory.)

Getting the Source
==================
Now that you have all this set up, on your machine, you can run gourmet from source, right? The only thing that remains is to actually get the source! There are two main ways of doing that:
* If you just want to use Gourmet, go to the [Launchpad download page](https://launchpad.net/gourmet/+download), download a .tar.gz package of the version you'd like to try, and extract it to a directory of your choosing.
* If you want to work on the code, you can pull the source directory from Git. We recommend [GitHub for Windows](http://windows.github.com/) as the windows Git client; it features both command-line tools (and a dedicated prompt called Git Shell) and a nifty GUI.
 * You might want to take a look at the [official Git tutorial](http://www.kernel.org/pub/software/scm/git/docs/gittutorial.html), or [GitHub Help pages](http://help.github.com/).
 * Get the source on a command prompt (preferably Git Shell) by typing 
<pre>git clone https://github.com/thinkle/gourmet.git</pre>
 * Alternatively, you might want to read the next section on Development tools to find out about more convenient ways to develop under Windows.

Development tools
=================
If you want to work from within an IDE, you might want to use [Eclipse](http://www.eclipse.org) with some useful plugins, which you install by entering their download locations into Eclipse's Help > Install new Software... dialog:

* EGit and GitHub Mylyn Connector
 * are for working with Git repositories, and GitHub issues integration into Eclipse, see http://eclipse.github.com; download locations: http://download.eclipse.org/egit/updates and http://download.eclipse.org/egit/github/updates
* PyDev
 * is for Python development; its download location is http://pydev.org/updates
* EclipseNSIS
 * if you want to produce a windows installer package; download location: http://eclipsensis.sourceforge.net/update

Wit EGit installed, go to File > Import... > Git > Git repository and enter either of the URIs found in the "Getting the Source" section, depending on your privileges. The rest of the importing process should be fairly intuitive. For pulling updates and pushing commits, use a git prompt as EGit does not natively support these operations at the stage of this writing (2009-12-21).

Running Gourmet
===============
Now that you got the source too, how do you run gourmet? For once, this is pretty simple.
* First, let us setup Gourmet properly. Open up an Administrator command prompt, go to the directory where you put the gourmet source tree, and type
<pre>python setup.py build_i18n -m</pre>
 * While Windows XP users will just need to use the regular command prompt, users of Windows Vista, 7, and later versions need to right-click on the command prompt and select "Run as Administrator". Otherwise, Windows' User Access Control (UAC) system will "sandbox" any actions you take from that prompt. This means that if you try to create or change files on your harddisk, Windows will create copies of them in a subdirectory of your user dir (<user>\AppData\Local\VirtualStore) to operate on instead -- in particular, you wouldn't find the files that the installation script creates in the location they should go to.
* Now, gourmet is set up properly, and you can type
<pre>python bin/gourmet</pre>
 * You can do this from a normal (non-admin) prompt - files that are created and/or changed by Gourmet while you're running it should be associated with you as a user anyway and therefore go to <user>\AppData\Roaming\Gourmet, by default.
This last command should start Gourmet, and you are in business!

Note: If you make a change to translation files or plugins, (say, to fix a bug), you have to run "python setup.py build_i18n -m" again to propagate the change, before running Gourmet. Otherwise you will not see the results.

Freezing the Executable
=======================
This step is optional - only if you want to freeze the source into an executable file. You would ordinarily not have any reason to do this if you already have gourmet running from source. Only if you are one of the people who is helping us make Windows distribution packages (or if you want to make your own executable because you are paranoid and do not trust other people's executables), would you ever care about this step. If you are still with me, well, read on.
* We use py2exe to freeze the executable from source. So get the latest [py2exe](http://www.py2exe.org/) package, and install it.
* Open up a command prompt, go to the directory where you have the Gourmet source, and type
<pre>C:\Python27\python.exe setup_win.py py2exe</pre>
* That will create a set of executables and the associated libraries in the "C:\Python27\dist" directory by default. If that directory is for some reason unsatisfactory for you, you will have to edit setup2.py and change it.
* Our script creates two executables - one for "debug" purposes, which shows the console where diagnostic messages can be printed, and one without. Both of these executables will also write any console output to a log file.
Congratulations, you now have frozen your very own Gourmet executables. Now, why did you do that? Might it be because you also want to create your own installer package? If so, read on to the next step.

Creating the installer distribution package
===========================================
This step is also completely optional - only if you want to create an installer exe package, which you could only want to do if you are one of the people helping us make Windows releases. Of course, you can only follow these steps AFTER you have frozen the executables, as per "Freezing the Executable".
* First, you need to get some software. You need the [Nullsoft Scriptable Install System (NSIS)](http://nsis.sourceforge.net/Main_Page). If you're not using Eclipse and the EclipseNSIS plugin, you also want to get the nice [HM NSIS Edit](http://hmne.sourceforge.net/) instead, which is kind of an IDE (Integrated Development Environment) for NSIS files that makes editing and compiling NSIS scripts a much easier task.
* Remember that GTK/Glade package you downloaded and installed back in the "Required Packages" section? Well, if you want to create an installer with GTK/Glade bundled in, you will now place that installer into the same directory as the NSIS script, so that it can be bundled.
* Now, open up HM NIS Edit, and from within that, open up our NSIS script, which is currently called "gourmet-installer-script-2.nsi" and is located in the "windows" subdirectory of the Gourmet source tree.
* First, you may want to edit the version number. Unfortunately, NSIS cannot automatically pull the version number out of source, it has to be input manually. The version is defined close to the top, on a line that looks like:
<pre>!define GOURMET_VERSION "0.15.3-2alpha2"</pre>
: Change that to whatever version it is that you are running.
* If you did not install Gourmet into "C:\Python27", you will have to do some more editing of this file, because the script assumes that python is in "C:\Python27". Specifically, you want to scroll down to the section that is called "Gourmet Install Section", and replace every instance of "C:\Python27" with your python install directory.
* Additionally, the script assumes that the executables that you have frozen are in "C:\Python27\dist". If they are not, that is something you will have to edit, as well. This is also located in the "Gourmet Install Section".
* If you want to make one with GTK/Glade integrated, then you will uncomment the line (close to the top) that looks like:
<pre>!define WITH_GTK</pre>
: If you want to make one without GTK/Glade, then you will comment it out. (You comment stuff out with a semicolon.) If you want to make these two different installers, you have to compile once with that line commented, and once uncommented. Unfortunately, there is no other way about it.
* Now, you are ready to compile the executable. Just press the "compile script" button in the toolbar, or use the keyboard shortcut "Ctrl-F9".

And you are done!