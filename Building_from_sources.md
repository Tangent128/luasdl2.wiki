Building from sources
=====================

-   Building from sources
    -   Requirements
    -   Installation
    -   Customizing the build
        -   Disable SDL\_mixer
        -   Disable SDL\_ttf
        -   Disable SDL\_net
        -   Disable SDL\_image
        -   Disable installation of examples
        -   Change the installation of libraries
        -   Change the installation directory of examples
        -   Changing the Lua version

Lua-SDL2 installation guide.

Requirements
------------

-   Lua (<http://lua.org>), mandatory (Lua 5.1, LuaJIT, Lua 5.2, or Lua 5.3)
-   SDL 2.0.1+ (<http://libsdl.org>), mandatory
-   CMake (<http://cmake.org>), for building only

And optional libraries for the official SDL modules:

-   SDL\_mixer (<http://www.libsdl.org/projects/SDL_mixer>)
-   SDL\_ttf (<http://www.libsdl.org/projects/SDL_ttf>)
-   SDL\_net (<http://www.libsdl.org/projects/SDL_net>)
-   SDL\_image (<http://www.libsdl.org/projects/SDL_image>)

Installation
------------

Take care to substitute version with the current Lua-SDL2 version.

    $ tar xvzf Lua-SDL2-version.tar.gz
    $ cd Lua-SDL2-version
    $ mkdir _build_
    $ cd _build_
    $ cmake ..
    $ make
    # make install

Customizing the build
---------------------

Several options are available. The following commands are expected to be ran in the *build* directory created above.

### Disable SDL\_mixer

    $ cmake .. -DWITH_MIXER=Off

### Disable SDL\_ttf

    $ cmake .. -DWITH_TTF=Off

### Disable SDL\_net

    $ cmake .. -DWITH_NET=Off

### Disable SDL\_image

    $ cmake .. -DWITH_IMAGE=Off

### Disable installation of examples

    $ cmake .. -DWITH_DOCS=Off

### Change the installation path of libraries

    $ cmake .. -DLUA_LIBDIR=/path/to/install/libraries

Note that this is relative to CMAKE\_INSTALL\_PREFIX.

### Change the installation directory of examples

    $ cmake .. -DWITH_DOCSDIR=/path/to/install/examples

Note that this is relative to CMAKE\_INSTALL\_PREFIX.

### Changing the Lua version

You can change the Lua version by setting the `WITH_LUAVER` CMake variable; supported values are:

-   **53**, Lua 5.3
-   **52**, Lua 5.2 (default)
-   **51**, Lua 5.1
-   **JIT**, LuaJIT

<!-- -->

    $ cmake .. -DWITH_LUAVER=JIT

It is sometimes useful to explicitly specify the path to the selected Lua version's include and library directories. The variables to set depend on the configured version:

    $ cmake .. -DWITH_LUAVER=53 -DLUA53_INCLUDE_DIR=/path/to/headers/

    $ cmake .. -DWITH_LUAVER=52 -DLUA52_INCLUDE_DIR=/path/to/headers/

    $ cmake .. -DWITH_LUAVER=51 -DLUA_INCLUDE_DIR=/path/to/headers/

    $ cmake .. -DWITH_LUAVER=JIT -DLUAJIT_INCLUDE_DIR=/path/to/headers/

Also note that the include directory should be the one directly containing the headers. We `#include <lua.h>`, not `#include <lua/lua.h>`.
