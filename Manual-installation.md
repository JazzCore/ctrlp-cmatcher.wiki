1. Get extension files with your favorite method. Example for Vundle:

    ```vim
    Plugin 'JazzCore/ctrlp-cmatcher'
    ```
2. Compile C extension.
  * On Linux/Unix systems:

      First, get Python header files. Example for Debian/Ubuntu:

      ```bash
      [sudo] apt-get install python-dev
      ```

      Then compile C module and install it as a Python module:

      ```bash
      cd ~/.vim/bundle/ctrlp-cmatcher/autoload/
      [sudo] python setup.py install
      ```
  * On Windows:

      Installation is similar to Linux version, but it can be more complicated becase of weird errors during compilation.

      First of all, make sure that you have ``python`` in your ``%PATH%``.

      Also you will need MinGW compiler suite installed. Dont forget to add ``C:\MinGW\bin`` to your ``%PATH%``.

      Then go to ``ctrlp-cmatcher\autoload`` dir and run:

      ```bash
      python setup.py build --compiler=mingw32
      python setup.py install
      ```

      If you are getting __gcc: error: unrecognized command line option '-mno-cygwin'__ error, follow [this fix](http://stackoverflow.com/questions/6034390/compiling-with-cython-and-mingw-produces-gcc-error-unrecognized-command-line-o).

3. Edit your ``.vimrc``:

  Add following line:

  ```vim
  let g:ctrlp_match_func = {'match' : 'matcher#cmatch' }
  ```
