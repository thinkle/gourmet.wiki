The first step will be to get fink set up and running. The following instructions all assume you have fink installed and that you have a terminal set up with the proper paths to run executables in the fink directories (/sw/bin/, etc.). If that's all greek to you, you'll need to start by doing some reading here: http://finkproject.org/ -- more specifically, this might be a good starting place: http://www.finkproject.org/download/index.php?phpLang=en

To create the fink package, you need a gourmet.info file. As a starting point, you can download the one for 0.15.9-1 from the fink repository at http://pdb.finkproject.org/pdb/package.php/gourmet

You then want to save that file into the following location:<br>
/sw/fink/dists/local/main/finkinfo/gourmet.info

Now, you can run:

    $ fink validate
    $ fink fetch gourmet
    ...
    $ fink -m --build-as-nobody rebuild gourmet
    ...
    Reading Package Lists... Done
    Building Dependency Tree... Done
    $

Now you can install gourmet and run it to make sure it worked!

    $ fink install gourmet
    ...
    Setting up gourmet (0.15.9-1) ...
    $ gourmet
    No gnome player
    No windows player
    Player is  gourmet.sound.Player
    ...</pre>

Further resources:
* http://finkproject.org/doc/packaging/index.php
* http://finkproject.org/doc/quick-start-pkg/index.php