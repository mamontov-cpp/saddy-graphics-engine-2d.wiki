## Embedded in engine

You don't have to install those libraries separately to compile engine.

* [format](https://github.com/cppformat/cppformat) - used in core
* [tpunit++](https://github.com/tpounds/tpunitpp) - used in core
* [GLext](http://sourceforge.net/projects/glextwin32/) - used in core
* [picojson](https://github.com/kazuho/picojson), exact version taken from [here](https://code.google.com/p/tmlib-cpp/source/browse/trunk/samples/picojson-sample/picojson.h) - used in core
* [ttmath](http://www.ttmath.org/) - used in core
* [boost](http://www.boost.org/) - was used in core, dropped in 1.7.0 (used version is 1.59.0)
* Some part of [SDL](https://www.libsdl.org/) code, related to message boxes was used.

## Embedded in plugins

You don't have to install those libraries separately to compile related plugins.

* [duktape](https://github.com/svaarala/duktape) - embedded as plugin.
* [framepacker](https://github.com/paladin-t/framepacker) - embedded in atlasgen.

## Required for tools/libraries

* [Freetype](http://www.freetype.org/) - required for freetype plugin
* [Ruby](https://www.ruby-lang.org/ru/) - required for some preprocessing and tools, like Ruby version of atlasgen
* Up to **1.5.3** [DevIL gem](https://github.com/banister/devil) - required for Ruby version of atlasgen. Use [this](https://github.com/mamontov-cpp/devil) version if first does not work
* [Qt](http://www.qt.io/) - required for Qt version of atlasgen, exporter, ifaceed
* [irrKlang](http://www.ambiera.com/irrklang/) - required for irrKlang plugin
* [CMake](https://cmake.org/) - required for building with GCC since 1.6.0
