# Goal

My main goal is to build a single distribution that works with (ideally) Python 2.7, and >3.5 and .NET Framework, CoreCLR and Mono.

## CLR loading

- Split the CLR loading code off into a separate library (maybe implemented using CFFI or direct ctypes to simplify build and distribution)
- Unify this CLR loader such that it can work with Mono and CoreCLR at least (for .NET Framework we might still rely on the existing UnmanagedExports-based loader)

The new `clr` module could maybe use the existing `clr` name from pypi, the author of that library was nice enough to rename it on our request. It should provide a clear interface to load a particular VM and provide "direct interop" on it, i.e. it should be a low-level variant of pythonnet. In the end, we should do something like

    import clr
    vm = clr.start_vm(".NET Framework")
    ass = vm.add_reference("Python.Runtime", path=sth)
    ass.call_static("Python.Runtime.Runtime", "Initialize", [my_python_dll, my_python_version])
    clr.set_vm(vm)
    clr.install_import_hook(ass)


## Runtime

First, convert the whole library to pure .NET Standard (maybe 1.0 if possible to stay compatible with .NET Framework down to 4.5). That way we can distribute (AFAICT) a single DLL that is loadable in all targets (Mono >=4, CoreCLR >=1, .NET Framework >=4.5).

Since we already do a lot of things in the Runtime class dynamically, we can go one step further and actually get rid of all static checks for the Python version we are running. As a first step to this, we can at unify the way the `interop*.cs` files are processed. They are generated at compile time, but in the end we only use them "dynamically" by getting offsets from them, which we could easily store as pure data and generated for all interesting Python versions in one go, maybe by just retrieving the corresponding headers from github or just including them in the distribution. The `geninterop` code should then generate an offsets file (maybe just straight CSV or something of that sort to keep the dependencies to a minimum) for all version/flags/platform variants that is embedded into the DLL.

We can also remove the static references to DLLs. As far as I can see, if symbols are already available, a `DllImport` attribute will not try to load that DLL again. This is obvious by the way we use the symbols when we load directly from Python, where we set the DLL name to `"__Internal"`. So we can go one step further and always set the name in the `DllImport` attributes to something nonsensical like this and enforce the loading of the DLL before using the `NativeMethods` shim. In case the loader tries to evaluate the symbols even before usage of a class, we can extract this to a set of small separate DLLs per platform (Windows vs Unix), otherwise we can just have multiple implementations of a single interface here.

The DLL can then be resolved using normal runtime code, ideally it's passed to us as outlined above explicitly along with its version and runtime parameters s.t. we can select the right "mode" and interop offsets.