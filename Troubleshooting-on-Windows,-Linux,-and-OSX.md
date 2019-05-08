Welcome to the pythonnet troubleshooting wiki on Windows, Linux, and OSX!

If you get errors first things to check

# Latest pythonnet is installed

Pythonnet consists of 2 DLLs: clr.pyd (clr.so or clr.dylib on Linux and OSX) and Python.Runtime.dll, first DLL is used to embed .NET in CPython with `import clr` statement and second DLL is used to embed CPython in .NET.

## From PYPI

`pip install pythonnet [--pre] -U` (--pre gets the latest development build uploaded to PyPI)

## Built from master branch on github

https://github.com/pythonnet/pythonnet/tree/master

Note that you need to have pip, wheel, setuptools installed. Also Windows SDK or Visual Studio (at least free version) need to be installed, since build process locates and uses `msbuild.exe` and `mt.exe`.

`RGiesecke.DllExport` from [Unmanaged Exports](https://www.nuget.org/packages/UnmanagedExports) does not support non-English ILdasm generated IL file. You can inspect `RGiesecke.DllExport` with [ILSPY](http://ilspy.net/) to fix it. Find and change "// Code" to you system language it in `RGiesecke.DllExport.Parsing.Actions.DeleteExportAttributeParserAction.Execute`:

https://github.com/3F/DllExport/blob/master/RGiesecke.DllExport/Parsing/Actions/DeleteExportAttributeParserAction.cs#L17

Alternative solution is just to change system language to English before building `clrmodule` project.

### 1. Build in Visual Studio

The correct set of compilation symbols are selected with `UCS2` (`UCS4` for `Mono`), `x86` or `x64` build of CPython and Python version flag (`PYTHON2..PYTHON3`, `PYTHON27..PYTHON36`). Visual Studio provides `Release/Debug`, `Mono/Windows`, `Python 2/3`, `x86/x64` configurations from solution, but `PYTHON34..PYTHON36` flags need to be set manually in the properties of the projects `Python.Runtime.csproj` and `clrmodule.csproj`.

Copy clr.pyd and Python.Runtime.DLL to `PYTHONFOLDER\Lib\site-packages\` or include their location path to search paths 

### 2. Build and install from command-line

If you have Visual Studio installed, run Developer Command Prompt for VS as it has all the development paths set up. Otherwise you may experience `RuntimeError: mt.exe could not be found` when trying to install via pip.

If GIT is installed, execute:
`pip install git+https://github.com/pythonnet/pythonnet -U --force`

Note that due to this issue `--egg` option is required temporarily:

https://github.com/pythonnet/pythonnet/issues/555

or from local pythonnet source directory:
`python.exe setup.py bdist_wheel`
at runtime or with environment variables.

And install this wheel: 

`pip install --no-index --find-links=.\dist\ pythonnet`

Note that `pip install wheel` is requirement for building wheels. 

To install on Linux some dependencies are required such as:
* Mono-complete or Mono-devel (https://www.mono-project.com/download/stable/#download-lin), at least version 4.8
* clang (`sudo apt-get install clang`)
* glib (`sudo apt-get install libglib2.0-dev`)
* python-dev

# CPython 2.7-3.6 installed 

Installed CPython is reachable by %PATH% or %PYTHONHOME% environment variables.

# .NET 4.0+ is installed

Pythonnet relies DLR and Hashset only added since CLR 4.0.

# No left-over 

No left-over pythonnet assemblies in CPython folders (such as site-packages) or in GAC for CLR 2/4.

# 3 WinForms demos

Make sure that all 3 WinForms demos are showing without errors:
* `helloform.py`
* `splitter.py`
* `wordpad.py`

# nPython.exe console apps works

nPython.exe shows an example of embedding CPython runtime in C# application using pythonnet.

# Tests passing

Make sure that all Python tests are passing locally by running these commands:
`pip install pytest`
`python -m pytest`. 

Note that Python.Test.dll needs to be copied to `PYTHONFOLDER\Lib\site-packages\`. 

You can also run `NUnit` tests for embedding CPython in .NET using `Python.EmbeddingTest.dll`.

# Read the tutorials:

https://pythonnet.github.io
https://github.com/pythonnet/pythonnet/blob/master/README.md

# Importing and adding references to .NET assemblies from Python:

`clr.AddReference("Assembly_Name")` works by looking at "Assembly_Name" without ".DLL"

Add path of .NET assembly "Assembly_Name" to `sys.path` before using it from Python.

`import Namespace_In_CLR` works by importing the .NET namespace "Namespace_In_CLR" in assembly "Assembly_Name", which can be different!

# Common errors

System.BadImageFormatException: 'Could not load file or assembly 'Python.Runtime...' - mismatch of architecture (x86, x64) between Python and .NET.

"Unable to load DLL pythonXX": CPython is not installed, or not registered in `%PATH%` and `%PYTHONHOME%` environment variables. Alternatively set `PythonEngine.PythonHome` property before initializing Python runtime. More details in these issues: 

https://github.com/pythonnet/pythonnet/issues/259
https://github.com/pythonnet/pythonnet/issues/463
https://github.com/pythonnet/pythonnet/issues/467


# Report back

* Report wrong result or exception and traceback

* Report minimal reproducible exception or wrong result

* The versions and x86/x64 architecture of your Python, .NET/Mono, and OS.

# Assembly binding errors

When using .NET DLLs from pythonnet, analyze assembly binding errors using [fuslogvw.exe](https://msdn.microsoft.com/en-us/library/e74a18c4.aspx).

When not sure about namespaces in the DLL, then use [ILSPY](http://ilspy.net/) for this purpose.

# Check history

Check stackoverflow, mailing list archive, and past github issues:

http://stackoverflow.com/questions/tagged/python.net

https://mail.python.org/pipermail/pythondotnet

https://github.com/pythonnet/pythonnet/issues

# OSX Notes:

Please review these issues with common pitfalls on Mac OSX:

* [Install pythonnet 2.3.0 on mac #525](../issues/525)
* [Can't install pythonnet with Mono 5 #470](../issues/470)
* [installing pythonnet on Mac Sierra #465](../issues/465)
* [Libraries missing after setup.py install on OSX #392](../issues/392)
* [Python.Runtime.dll.config under Mac OSX, Anaconda and brew mono #120
](../issues/120)

There are currently (2017-11-20) two options for installing mono on OSX:
1. [Homebrew formula for building mono-5.0.1.1](http://brewformulas.org/Mono)
2. [Xamarin Latest Mono Mac Package](http://www.mono-project.com/download/#download-mac) which can also be install using [Homebrew-Cask](https://caskroom.github.io/), just [search for `mono-mdk`](https://caskroom.github.io/search), or [read the Caskroom docs](https://github.com/caskroom/homebrew-cask#learn-more)

## Installation instructions for Homebrew mono formula:

* `brew install pkg-config`
* `brew install glib --universal`
* `brew install mono`
* Set `PKG_CONFIG_PATH=/Library/Frameworks/Mono.framework/Versions/?.?.?/lib/pkgconfig`
* Manually add a symbolic link to the respective mono folder:
`/usr/local/your_python_path_here/lib`

└─ $ `ln -s /Library/Frameworks/Mono.framework/Versions/Current/lib/mono`

* `export DYLD_LIBRARY_PATH=/Library/Frameworks/Mono.framework/Versions/Current/lib`
* `USE_OSX_FRAMEWORKS=0 ARCHFLAGS="-arch x86_64" pip install git+https://github.com/pythonnet/pythonnet`

## Installation instructions for Homebrew-Cask mono-mdk:
You may need to `tap` the caskroom first.

    $ brew update  # update homebrew
    $ brew install pkg-config  # pkg-config is required to build PythonNET
    $ brew tap caskroom/cask  # may not be necessary
    $ brew cask install mono-mdk

To build PythonNET for High Sierra, the latest master branch of PythonNet is required.

    $ git clone https://github.com/pythonnet/pythonnet
    $ cd pythonnet/

Find where `mono-2.pc` is on your Mac.

    $ locate mono-2.pc  # use the output to set $PKG_CONFIG_PATH and mono version 

Use the location of `mono-2.pc` to replace `{mono version}` to build the Python wheel.

    $ PKG_CONFIG_PATH=/Library/Frameworks/Mono.framework/Versions/{mono version}/lib/pkgconfig/ python setup.py bdist_wheel

Install the `{pythonnet version}` for your `{cpython version}` and `{mac version}` found in the `dist` folder:

    $ pip install --user dist/pythonnet-{pythonnet version}-{cpython version}-{mac version}.whl

_Note_: The `--user` option is only required if installing into OSX system Python. **Omit if using virtual or conda environment!**