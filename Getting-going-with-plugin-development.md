Besides TCL you also need a few plugins to develop or update CiteULike plugins.

Get a CrossRef API key at http://www.crossref.org/requestaccount/ and put your
registered (and approved) email address in ${HOME}/.crossref-key

# Debian GNU/Linux dependencies

    sudo apt-get tcllib tdom

# running the test code

All this is explained in the plugin/HOWTO.txt, but do something like:

    ./driver.tcl parse http://dx.doi.org/10.7710/2162-3309.1223