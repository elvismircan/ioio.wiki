# Eclipse Troubleshooting Guide

> **Note**: Starting at software version 5.05, Eclipse is no longer supported as the development environment and build toolchain for IOIO. Instead, we have moved to [[Gradle and Android Studio|Building-IOIO-Applications-With-Gradle]], and the libraries are distributed in binary form as Maven packages. This page applies to versions 5.04 and below.

## Don't Panic!

The Android development environment is awesome! However, it may be a little daunting to set-up initially, especially if you have no prior experience with Android development or with the Eclipse IDE. Fear not the threatening red cross icons! Most problems are common and easy to work-around, and once you manage to build you project correctly *once*, the rest of the development is smooth (well, at least as far as the development tools are concerned, your bugs are still yours to find and fix...).

This page will list common problems, along with their solutions and their causes (which you don't *have* to read if you just want to fix the problem and move on with your life). If you encountered a problem not listed here, start a thread on [[the ioio-users mailing list|https://groups.google.com/forum/#!forum/ioio-users]] and someone will probably be there to help you. One recommendation before we begin: unless you have a good understanding of Eclipse and the Android SDK, you probably want to start with the [[ADT Bundle|http://developer.android.com/sdk/index.html]]. This is a package that contains Eclipse, Android SDK with the latest platform, ADT and a bunch of other stuff. In short, this will give you sort of a sterile, complete development environment to start with. Trying to install those things separately without really knowing what you're doing has a good chance of frustrating you.

This page is **not** intended to be a guide for setting up Eclipse **or** the Android SDK **or** for teaching you Android development or Java. There are plenty of resources for that on the Internet. Before even looking into IOIO, please make sure you are able to build, install and run a simple Android application. [[The Android "Building Your First App" guide|http://developer.android.com/training/basics/firstapp/index.html]] is a good place to start.

## General Diagnosis & Recovery Steps

- **First and most important: do not struggle with getting any other projects to build correctly before you get IOIOLibAndroid building!** All the other projects depend on IOIOLibAndroid, and will fail to build If their dependency doesn't build. If you see a red-cross icon next to the IOIOLibAndroid project, right click all the other projects (tip: you can select them all and then right-click once) and select "Close Project". Open the "Problems" view in Eclipse, through Window > Show View... > Problems. Then debug the IOIOLibAndroid build according to the suggestions below. Only once this is fixed, move on to IOIOLibBT and/or IOIOLibAccessory, if you are using them, and only then to your application project.
- Sometimes Eclipse just gets into a weird transient state. Right click the project and click Refresh. Then go to Project > Clean... and select "Clean all projects". We're assuming here that you are using "Build Automatically", which can be set under the "Project" menu. In many cases, just cleaning and rebuilding makes some build problems go away. In particular, **after trying each of the solutions proposed below, try a Clean-Build cycle**.

## Missing Build Target

### Symptoms
You are seeing an error message such as:

    Unable to resolve target 'android-3'
    Unable to resolve target 'android-7'
    Unable to resolve target 'android-10'
    Unable to resolve target 'Google Inc.:Google APIs:10'

<img src="https://lh5.googleusercontent.com/--fCTKONtqtc/ULXUrmblJ2I/AAAAAAAAlgc/Gp3D-53r5Es/s1005/unable-to-resolve-android.png">

### Solution
Right-click project > Properties > Android tab:

<img src="https://lh5.googleusercontent.com/-PhXz-sOx0_4/ULXUpoA1_jI/AAAAAAAAlf0/nqbEXEnnJ0M/s424/ioiolib-properties.png">

Make sure a Project Build Target is selected.
- For IOIOLibAndroid, it should be API 3 or greater.
- For IOIOLibBT, it should be API 7 or greater.
- For IOIOLibAccessory, it should be API 10 or greater **with the Google APIs**.
- For application projects, it should be API 3 or greater.

<img src="https://lh3.googleusercontent.com/-B7eVxLipyxc/ULXUrG3ZYII/AAAAAAAAlgM/c0YzAfCyBLw/s801/select-sdk.png">


If you want to add build targets, you need to install new SDKs from the Android SDK manager. Click this:

<img src="https://lh6.googleusercontent.com/-NidyxD1HW_M/ULXUqdo37nI/AAAAAAAAlgA/69tw8bcQk3w/s195/sdk-manager.png">

Then select the SDK to install:

<img src="https://lh4.googleusercontent.com/-nPMfCZkyG3w/ULXUpfE5zlI/AAAAAAAAlf4/2cz2bkLqMMI/s655/google-apis.png">

### Explanation
Which Android target to build against is part of the project configuration. Each user might have a different set of actual SDKs installed. The projects are released with the minimum required target configured for them.

## Missing Google APIs for IOIOLibAccessory

### Symptoms

You get any of the following errors on IOIOLibAccessory:

    UsbManager cannot be resolved
    UsbAccessory cannot be resolved to a type
    The import com.android.future cannot be resolved
    UsbManager cannot be resolved
    UsbAccessory cannot be resolved to a type

### Solution
RTFM. The previous issue told you to use a **Google APIs** target (API 10 or greater) on IOIOLibAccessory.

<img src="https://lh5.googleusercontent.com/-OmC2ArVHZ-8/ULXUqoFB90I/AAAAAAAAlgE/Stt0IzvLXQE/s635/select-google-apis.png">

### Explanation
The USB Accessory libraries have been released as Google-proprietary add-ons for Android 2.3.4, and only on Android 3.0 and higher they became a standard part of the SDK. Unfortunately, the API is slightly different, so for backward compatibility with Android 2.3.4 we have to use the proprietary libraries.

## Java Compiler Compliance Level

### Symptoms
You are getting something like this for any of the projects:

    Android requires compiler compliance level 5.0 or 6.0. Found '1.4' instead. Please use Android Tools > Fix Project Properties.
    Android requires compiler compliance level 5.0 or 6.0. Found '1.7' instead. Please use Android Tools > Fix Project Properties.

<img src="https://lh6.googleusercontent.com/-TfMkPd8MkA4/ULXUp9pNGLI/AAAAAAAAlgI/6xh-ZBs_ehU/s1011/java-17.png">

### Solution
As the error suggests, right click the project > Android Tools > Fix Project Properties

<img src="https://lh5.googleusercontent.com/-BWEdP1qvm6E/ULXUpSeOhdI/AAAAAAAAlfw/Nm3-Qz-4aug/s740/fix-properties.png">

If that doesn't work, you can fix it manually by opening the project properties (right click project > Properties). Then configure the Java Compiler settings as in the following picture:

<img src="https://lh5.googleusercontent.com/-Nx0_VJRZ77Y/ULXUqBZ_duI/AAAAAAAAlf8/ELxiPZwCt2g/s679/java-settings.png">

### Explanation
If that's what Android requires, who are we to argue?

## Project Dependency Issues

### Symptoms

One of the dependent projects (IOIOLibBT, IOIOLibAccessory or an application project) fail to build with something like:

    ConnectionLostException cannot be resolved to a type
    IOIOConnection cannot be resolved to a type
    IOIOConnection cannot be resolved to a type
    The import ioio.lib.api cannot be resolved
    The import ioio.lib.spi cannot be resolved
    ...

<img src="https://lh3.googleusercontent.com/-csgjvYAFfAQ/ULXUpDdFYnI/AAAAAAAAlfo/RwHV2lZDuAo/s1005/dependency-symptoms.png">

### Solution
IOIOLibAccessory and IOIOLibBT as well as any application project depend on IOIOLibAndroid. Application projects may additional depend on IOIOLibBT and/or IOIOLibAccessory. These two are optional: if you don't require Bluetooth support or OpenAccessory support in your project, you can simply remove the dependency, as explained below, and the application should build fine.

One of the dependent projects is either:
- **Doesn't exist in the workspace**: Import it!
- **Closed**: Open it!
- **Dependency is Broken**: This is indicated by a red-cross icon in the Android properties page. It can be easily fixed by removing the broken dependency and re-adding it.

<img src="https://lh3.googleusercontent.com/-cId9MuYU8HM/ULXUoV1cQCI/AAAAAAAAlfs/aqdXj0KDKwU/s801/broken-dependency.png">

### Explanation
The project dependency, among other things, tells the compiler where to search for some of the classes that the dependent project uses. If the depended project is not there, the compiler will (rightfully) complain.

## Corrupt Directory Structure for IOIOLibAndroid

### Symptoms

IOIOLibAndroid fails to build with the following errors:

    ConnectionLostException cannot be resolved to a type
    IncompatibilityException cannot be resolved to a type
    IOIO cannot be resolved to a type
    The import ioio.lib.api cannot be resolved
    ...

<img src="https://lh5.googleusercontent.com/-WCQy4amEUmg/ULXUoUUi0cI/AAAAAAAAlfk/cSoeSL-XM6Y/s1005/copy-projects-symptoms.png">

### Solution

Re-import IOIOLibAndroid, and make sure **not** to let Eclipse copy it into the workspace. If you want, you can copy the IOIOLib directory yourself into the workspace directory, and then import without copying.

<img src="https://lh4.googleusercontent.com/-_DVr4wED1U0/ULXUob4RbhI/AAAAAAAAlfg/bG3ZMJsACaM/s619/copy-projects.png">

### Explanation

The project files for IOIOLibAndroid are not in the root directory of IOIOLib and have some relative references to directories outside the project directory. The "copy to workspace" feature does not know about it, and those external sources end up missing.