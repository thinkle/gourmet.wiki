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