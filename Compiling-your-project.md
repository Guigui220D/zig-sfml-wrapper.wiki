## How to compile your project with this wrapper?

# OUTDATED: TODO: explain how to use with zig's zon package manager

### Adding this as a submodule

A good way to start is to add this repos as a submodule using git.

`git submodule add git@github.com:Guigui220D/zig-sfml-wrapper.git`

You can also simply download the source folder and add it to your project tree.

### Adding the package

In your build.zig build file, add the package to your compilation step. You will need to add `src/sfml/sfml.zig`. This will allow you to refer to this file as `sfml` or whatever you called it in `.addPackagePath(...)`.

Example:

```zig
const exe = b.addExecutable("main", "src/main.zig");
exe.addPackagePath("sfml", "sfml-wrapper/src/sfml/sfml.zig");
```

### Adding the system library

*If the system libraries are not provided by the system*, you will first need to add the lib folder path before linking. You shall do that through `.addLibPath(...)`. Of course you will need to provide a path to the csfml libs you downloaded. 

Next, link those four libraries (or only those you need):

- csfml-graphics
- csfml-system
- csfml-window
- csfml-audio
- csfml-network

If this failed, make sure the compiler can reach them (for instance the addLibPath() could be wrong). You can add csfml-network as well, but those functionalities of the CSFML aren't wrapped (yet) in this project.

### Including the c headers

The wrapper uses `@cImport()` and `@cInclude()` in `src/sfml/sfml_import.zig`. Those files will have to be found by the compiler so you need to provide their folder in the build script with `.addIncludeDir("csfml/include")` (or whatever the path is). Don't include the SFML folder in that path because the `@cIncludes()` go through that folder.

### Adding the dynamic link libraries

You will need your program to be able to reach the dynamic libs. On windows, those are the DLLs you need, you can for instance put them in the project directory.

- csfml-system-2.dll
- csfml-window-2.dll
- csfml-graphics-2.dll
- csfml-audio-2.dll (and openal32.dll)
- csfml-network-2.dll

If you forget these, the build error could be a little bit cryptic. On linux, if libcsfml is properly installed, the program will be able to reach them automatically without you having to put them in the directory.

## How to compile the examples?

This repos has a build.zig file for tests and examples. It has steps called `test` and `run-[example_name]` (see [[Examples]] for a list of the examples you can test). Right now this build.zig file is a bit dumb and is only for me, on windows. Feel free to upgrade it to work in more situations. You can refer to the section above to make it work.

## Build.zig example

Here is an example of how I compile most of my sfml projects:

```zig
const Builder = @import("std").build.Builder;

pub fn build(b: *Builder) void {
    const target = b.standardTargetOptions(.{});
    const mode = b.standardReleaseOptions();

    const exe = b.addExecutable("sfml", "src/main.zig");
    exe.linkLibC();
    exe.addPackagePath("sfml", "sfml-wrapper/src/sfml/sfml.zig");
    exe.addLibPath("csfml/lib/msvc/"); // In the case of windows
    exe.linkSystemLibrary("csfml-graphics");
    exe.linkSystemLibrary("csfml-system");
    exe.linkSystemLibrary("csfml-window");
    exe.linkSystemLibrary("csfml-audio");
    exe.addIncludeDir("csfml/include/"); // Not always necessary
    exe.setTarget(target);
    exe.setBuildMode(mode);
    exe.install();

    const run_step = b.step("run", "Run the game");
    run_step.dependOn(&exe.run().step);
}
```

And here is how I organize my project tree when working on windows:

+ sfml-wrapper
+ csfml
+ + include
+ + lib
+ src
+ build.zig

On linux, you don't need to put the csfml headers and lib files in the project directory if the lib is installed on the system.