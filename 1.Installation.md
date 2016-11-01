## Running Sophie

Precompiled jars and a .deb package can be downloaded from the [releases page](https://github.com/fengtan/sophie/releases).

Either run the jar archive:

    java -jar sophie-1.0.0-linux-with-dependencies.jar

Or install the .deb package if you are on Debian/Ubuntu:

    sudo dpkg -i sophie_1.0.0_all.deb
    man sophie
    sophie &

## Compiling the sources

    git clone https://github.com/fengtan/sophie
    cd sophie
    mvn clean install -P linux # linux, macosx or win32

This will compile the sources into the jars and .deb package:

    ls target
    sophie_1.0.0_all.deb
    sophie-1.0.0.jar
    sophie-1.0.0-linux-with-dependencies.jar
