## Install the requirements

The first step will be to ensure that the follow requirements are installed on your system :
- Windows SDK
- cmake 3.10 +
- qt 5 
- conan


The following requirements will be installed via Conan during the build process :
- boost/1.73.0
- gtest/1.10.0
- fmt/7.0.1
- sqlite3/3.32.3

The next step is to clone the git repository :

### Debug mode
```bash
git clone https://github.com/jeremydumais/TeacherHelper.git
cd TeacherHelper
mkdir build
cd build
conan install .. -s build_type=Debug -s compiler="Visual Studio" -s compiler.runtime=MDd --build=missing
```

### Release mode
```bash
git clone https://github.com/jeremydumais/TeacherHelper.git
cd TeacherHelper
mkdir build
cd build
conan install .. -s build_type=Release -s compiler="Visual Studio" -s compiler.runtime=MD --build=missing
```

## Build the application

You may have to indicate to CMake the QT package configuration file, so replace the path below with yours.

### Debug mode
```bash
cmake -DQt5_DIR="C:\\Qt\\5.15.0\\msvc2019_64\\lib\\cmake\\Qt5" ..
cmake --build .
```
### Release mode
```bash
cmake -DCMAKE_BUILD_TYPE=Release -DQt5_DIR="C:\\Qt\\5.15.0\\msvc2019_64\\lib\\cmake\\Qt5" ..
cmake --build . --config Release
```

## Launching the application

```bash
"bin\TeacherHelperApp.exe"
```

## Run the unit tests

You can run every library tests manually like the example below : 
```bash
bin\Models_unittests.exe
```

![Unit tests example](https://github.com/jeremydumais/TeacherHelper/raw/medias/UnitTestsExample.png)

## Build the application without the unit tests

```bash
cmake -DBUILD_TESTING=off -DQt5_DIR="C:\\Qt\\5.15.0\\msvc2019_64\\lib\\cmake\\Qt5" ..
cmake --build .
```