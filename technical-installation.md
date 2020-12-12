# Environment setup

This page describe how to setup a proper development environment. We use QtCreator as IDE. This IDE already provide a configured environment for using Qt framework. So very little configuration will be needed.

## Install QtCreator

Download and install Qt & QtCreator from https://qt.io.

## Add yaml-cpp library

### Linux (Debian based)

Very easy: `apt install pkg-config libyaml-cpp-dev` and that's it (yay!)

### Windows

1. Download an archive of the source code at https://github.com/jbeder/yaml-cpp.
2. Extract the archive anywhere you want on your computer.
3. Open QtCreator and open a new project by selecting the `CMakeLists.txt` file from the extracted archive.
4. Select the **Default** build (you won't need the others). Eventually customize the build directory.
[[https://github.com/Vinorcola/CityBuilderEngine/blob/master/assets/doc/images/yaml-cpp-windows-project-config.png|alt=Select build]]
5. Compile the project (*Ctrl + B*)
6. While the build is running, copy the `include\yaml-cpp` folder from the extracted archive into the `vendor/include` directory of the **CityBuilderEngine**.
7. Once the build is done, copy the `libyaml-cpp.a` file generated into the compile directory into the `vendor/yaml-cpp` directory (create it if not exists).

You should have the following file structure in the `vendor` directory:

```
vendor/
    include/
        yaml-cpp/
            [...]
    yaml-cpp/
        libyaml-cpp.a
```

### Setup CityBuilderEngine

When you setup the project in QtCreator, make sur you configure the working directory to be at the root of this repository. You can configure this by clicking on **Projects** > **Run** > **Execution** >> **Working directory**.

There you go!