## Install the requirements

The first step will be to ensure that the follow requirements are installed on your system :
- gcc
- cmake 3.10 +
- qt 5 
- conan

You can use brew to install the requirements. Ex. 
```bash
brew install qt
```

The following requirements will be installed via Conan during the build process :
- boost/1.73.0
- gtest/1.10.0
- fmt/7.0.1
- sqlite3/3.32.3

The next step is to clone the git repository :

```bash
git clone https://github.com/jeremydumais/TeacherHelper.git
cd TeacherHelper
mkdir build
cd build
```

## Build the application

You may have to indicate to CMake the QT package configuration file, so replace the path below with yours.

### Debug mode
```bash
cmake -DQt5_DIR="/usr/local/Cellar/qt/5.15.0/lib/cmake/Qt5" ..
cmake --build .
```
### Release mode
```bash
cmake -DCMAKE_BUILD_TYPE=Release -DQt5_DIR="/usr/local/Cellar/qt/5.15.0/lib/cmake/Qt5" ..
cmake --build .
```

## Install the application

```bash
make install
```

## Launching the application

```bash
TeacherHelperApp
```

## Run the unit tests

You can run every library tests manually like the example below : 
```bash
./bin/Models_unittests
```

or you can run all the unit tests with the following script :
```bash
sh ../runUnitTests.sh
```

![Unit tests example](https://github.com/jeremydumais/TeacherHelper/raw/medias/UnitTestsExample.png)

## Build the application without the unit tests

```bash
cmake -DBUILD_TESTING=off -DQt5_DIR="/usr/local/Cellar/qt/5.15.0/lib/cmake/Qt5" ..
make
```