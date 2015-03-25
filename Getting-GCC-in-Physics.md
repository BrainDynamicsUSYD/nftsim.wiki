The current distribution of RHEL6 on the School of Physics computers has an older version of GCC that does not support the C++11 standard features. Binaries for a newer version of GCC, along with a number of other programs, are available from other Physics users. You simply need to add a single line to your .cshrc or .bashrc depending on your shell.

---

###csh

If you aren't sure what shell you have, you are probably using `csh`. Copy the following command into a terminal and run it _once_. 

    echo "source ~jpal8929/.local/bin/source.csh" >> ~/.cshrc

Then open a new terminal window and type `which gcc` - you should see

    > which gcc
    /suphys/jpal8929/.local/bin/gcc


**If this does not work**, open the file `~/.cshrc` in your text editor and make sure that you have the line

    source ~jpal8929/.local/bin/source.csh

at the end of your file.

---

### bash

If you are using bash, you have probably done so by special request to Seb. Source `~jpal8929/.local/bin/source.bash` to add the relevant folders to your path