# Python for .NET

Python for .NET (`pythonnet`) is a package that gives Python programmers nearly seamless integration with the .NET 4.0+ Common Language Runtime (CLR) on Windows and Mono runtime on Linux and OSX. Python for .NET provides a powerful application scripting tool for .NET developers. Using this package you can script .NET applications or build entire applications in Python, using .NET services and components written in any language that targets the CLR (C#, VB.NET, F#, C++/CLI).

Note that this package does not implement Python as a first-class CLR language - it does not produce managed code (IL) from Python code. Rather, it is an integration of the CPython engine with the .NET or Mono runtime. This approach allows you to use CLR services and continue to use existing Python code and C-API extensions while maintaining native execution speeds for Python code. If you are interested in a pure managed-code implementation of the Python language, you should check out the [IronPython](http://www.ironpython.com/) project, which is in active development.

Python for .NET is currently compatible and tested with Python releases `2.7`, `3.3`, `3.4`, `3.5`, and `3.6`. Current releases are available at the [Python for .NET website](http://pythonnet.github.io/). To subscribe to the [Python for .NET mailing list](http://mail.python.org/mailman/listinfo/pythondotnet) or read the [online archives](http://mail.python.org/pipermail/pythondotnet/) of the list, see the [mailing list information](http://mail.python.org/mailman/listinfo/pythondotnet) page. Use the [Python for .NET issue tracker](http://github.com/pythonnet/pythonnet/issues) to report issues.

- This page provides a detailed overview of Python for .NET, as well as some basic usage examples. Many other examples can be found in the demos and unit tests for the package.
- Checkout the PythonNet code from github.
- Download releases for various versions of Python and CLR.

## Installation

Python for .NET is available as a source release on [GitHub](https://github.com/pythonnet/pythonnet/releases) and as a binary wheel distribution for all supported versions of Python and the common language runtime from the [Python Package Index](https://pypi.python.org/pypi/pythonnet).

The source release is a self-contained "private" assembly. Just unzip the package wherever you want it, cd to that directory, build the solution `python setup.py build_ext --inplace`. Once you start up Python or IPython interpreter in this directory or append this directory to `sys.path`, then after `import clr` statement .NET assemblies can be used. You can also run `nPython.exe` (`mono nPython.exe` on `*nix`) to check how python can be embedded in console .NET application. Note that the source release does not include a copy of the CPython runtime, so you will need to have installed Python on your machine before using the source release.

**Running on Linux/Mono**: Unit testing shows that PythonNet will run under [Mono](http://www.go-mono.com/), though the Mono runtime is less supported so there still may be problems.

## Getting Started

A key goal for this project has been that Python for .NET should "work just the way you'd expect in Python", except for cases that are .NET specific (in which case the goal is to work "just the way you'd expect in C#"). In addition, with the IronPython project having established a community, it is my goal that code written for IronPython run without modification under Python for .NET.

If you already know Python, you can probably finish this readme and then refer to .NET docs to figure out anything you need to do. Conversely if you are familiar with C# or another .NET language, you probably just need to pick up one of the many good Python books or read the Python tutorial online to get started.

A good way to start is to interactively explore .NET usage in python interpreter by following along with the examples in this document. If you get stuck, there are also a number of demos and unit tests located in the source directory of the distribution that can be helpful as examples.

## Importing Modules

Python for .NET allows CLR namespaces to be treated essentially as Python packages.

```py
from System import String
from System.Collections import *
```

Types from any loaded assembly may be imported and used in this manner. To load an assembly, use the `AddReference` function in the `clr` module:

```py
import clr
clr.AddReference("System.Windows.Forms")
from System.Windows.Forms import Form
```

**Note** Earlier releases of Python for .NET relied on "implicit loading" to support automatic loading of assemblies whose names corresponded to an imported namespace. Implicit loading still works for backward compatibility, but will be removed in a future release so it is recommended to use the `clr.AddReference` method.

Python for .NET uses the PYTHONPATH (sys.path) to look for assemblies to load, in addition to the usual application base and the GAC. To ensure that you can implicitly import an assembly, put the directory containing the assembly in `sys.path`.

## Using Classes

Python for .NET allows you to use any non-private classes, structs, interfaces, enums or delegates from Python. To create an instance of a managed class, you use the standard instantiation syntax, passing a set of arguments that match one of its public constructors:

```py
from System.Drawing import Point

p = Point(5, 5)
```

In most cases, Python for .NET can determine the correct constructor to call automatically based on the arguments. In some cases, it may be necessary to call a particular overloaded constructor, which is supported by a special `__overloads__` attribute, which will soon be deprecated in favor of iPy compatible "Overloads", on a class:

```py
from System import String, Char, Int32

s = String.Overloads[Char, Int32]('A', 10)
s = String.__overloads[__Char, Int32]('A', 10)
```

## Using Generics

Pythonnet also supports generic types. A generic type must be bound to create a concrete type before it can be instantiated. Generic types support the subscript syntax to create bound types:

```py
from System.Collections.Generic import Dictionary
from System import *

dict1 = Dictionary[String, String]()
dict2 = Dictionary[String, Int32]()
dict3 = Dictionary[String, Type]()
```

When you pass a list of types using the subscript syntax, you can also pass a subset of Python types that directly correspond to .NET types:

```py
dict1 = Dictionary[str, str]()
dict2 = Dictionary[str, int]()
dict3 = Dictionary[str, Decimal]()
```

This shorthand also works when explicitly selecting generic methods or specific versions of overloaded methods and constructors (explained later).

You can also subclass managed classes in Python, though members of the Python subclass are not visible to .NET code. See the `helloform.py` file in the `/demo` directory of the distribution for a simple Windows Forms example that demonstrates subclassing a managed class.

## Fields And Properties

You can get and set fields and properties of CLR objects just as if they were regular attributes:

```py
from System import Environment

name = Environment.MachineName
Environment.ExitCode = 1
```

## Using Indexers

If a managed object implements one or more indexers, you can call the indexer using standard Python indexing syntax:

```py
from System.Collections import Hashtable

table = Hashtable()
table["key 1"] = "value 1"
```

Overloaded indexers are supported, using the same notation one would use in C#:

```cs
items[0, 2]

items[0, 2, 3]
```

## Using Methods

Methods of CLR objects behave generally like normal Python methods. Static methods may be called either through the class or through an instance of the class. All public and protected methods of CLR objects are accessible to Python:

```py
from System import Environment

drives = Environment.GetLogicalDrives()
```

It is also possible to call managed methods `unbound` (passing the instance as the first argument) just as with Python methods. This is most often used to explicitly call methods of a base class.

**Note** There is one caveat related to calling unbound methods: it is possible for a managed class to declare a static method and an instance method with the same name. Since it is not possible for the runtime to know the intent when such a method is called unbound, the static method will always be called.

The docstring of CLR a method (`doc`) can be used to view the signature of the method, including overloads if the CLR method is overloaded. You can also use the Python `help` method to inspect a managed class:

```py
from System import Environment

print(Environment.GetFolderPath.__doc__)

help(Environment)
```

## Overloaded and Generic Methods

While Python for .NET will generally be able to figure out the right version of an overloaded method to call automatically, there are cases where it is desirable to select a particular method overload explicitly.

Methods of CLR objects have an `__overloads__`, which will soon be deprecated in favor of iPy compatible Overloads, attribute that can be used for this purpose:

```py
from System import Console

Console.WriteLine.Overloads[bool](true)
Console.WriteLine.Overloads[str]("true")
Console.WriteLine.__overloads[__int](42)
```

Similarly, generic methods may be bound at runtime using the subscript syntax directly on the method:

```py
someobject.SomeGenericMethod[int](10)
someobject.SomeGenericMethod[str]("10")
```

## Delegates And Events

Delegates defined in managed code can be implemented in Python. A delegate type can be instantiated and passed a callable Python object to get a delegate instance. The resulting delegate instance is a true managed delegate that will invoke the given Python callable when it is called:

```py
def my_handler(source, args):
    print('my_handler called!')

# instantiate a delegate
d = AssemblyLoadEventHandler(my_handler)

# use it as an event handler
AppDomain.CurrentDomain.AssemblyLoad += d
```

Multicast delegates can be implemented by adding more callable objects to a delegate instance:

```py
d += self.method1
d += self.method2
d()
```

Events are treated as first-class objects in Python, and behave in many ways like methods. Python callbacks can be registered with event attributes, and an event can be called to fire the event.

Note that events support a convenience spelling similar to that used in C#. You do not need to pass an explicitly instantiated delegate instance to an event (though you can if you want). Events support the `+=` and `-=` operators in a way very similar to the C# idiom:

```py
def handler(source, args):
    print('my_handler called!')

# register event handler
object.SomeEvent += handler

# unregister event handler
object.SomeEvent -= handler

# fire the event
result = object.SomeEvent(...)
```

## Exception Handling

You can raise and catch managed exceptions just the same as you would pure-Python exceptions:

```py
from System import NullReferenceException

try:
    raise NullReferenceException("aiieee!")
except NullReferenceException as e:
    print(e.Message)
    print(e.Source)
```

## Using Arrays

The type `System.Array` supports the subscript syntax in order to make it easy to create managed arrays from Python:

```py
from System import Array

myarray = Array[int](10)
```

Managed arrays support the standard Python sequence protocols:

```py
items = SomeObject.GetArray()

# Get first item
v = items[0]
items[0] = v

# Get last item
v = items[-1]
items[-1] = v

# Get length
l = len(items)

# Containment test
test = v in items
```

Multidimensional arrays support indexing using the same notation one would use in C#:

```py
items[0, 2]

items[0, 2, 3]
```

## Using Collections

Managed arrays and managed objects that implement the IEnumerable interface can be iterated over using the standard iteration Python idioms:

```py
domain = System.AppDomain.CurrentDomain

for item in domain.GetAssemblies():
    name = item.GetName()
```

## Using COM Components

Using Microsoft-provided tools such as `aximp.exe` and `tlbimp.exe`, it is possible to generate managed wrappers for COM libraries. After generating such a wrapper, you can use the libraries from Python just like any other managed code.

Note: currently you need to put the generated wrappers in the GAC, in the PythonNet assembly directory or on the PYTHONPATH in order to load them.

## Type Conversion

Type conversion under Python for .NET is fairly straightforward - most elemental Python types (string, int, long, etc.) convert automatically to compatible managed equivalents (String, Int32, etc.) and vice-versa. Note that all strings returned from the CLR are returned as unicode.

Types that do not have a logical equivalent in Python are exposed as instances of managed classes or structs (System.Decimal is an example).

The .NET architecture makes a distinction between `value types` and `reference types`. Reference types are allocated on the heap, and value types are allocated either on the stack or in-line within an object.

A process called `boxing` is used in .NET to allow code to treat a value type as if it were a reference type. Boxing causes a separate copy of the value type object to be created on the heap, which then has reference type semantics.

Understanding boxing and the distinction between value types and reference types can be important when using Python for .NET because the Python language has no value type semantics or syntax - in Python "everything is a reference".

Here is a simple example that demonstrates an issue. If you are an experienced C# programmer, you might write the following code:

```py
items = System.Array.CreateInstance(Point, 3)
for i in range(3):
    items[i] = Point(0, 0)

items[0].X = 1 # won't work!!
```

While the spelling of `items[0].X = 1` is the same in C# and Python, there is an important and subtle semantic difference. In C# (and other compiled-to-IL languages), the compiler knows that Point is a value type and can do the Right Thing here, changing the value in place.

In Python however, "everything's a reference", and there is really no spelling or semantic to allow it to do the right thing dynamically. The specific reason that `items[0]` itself doesn't change is that when you say `items[0]`, that getitem operation creates a Python object that holds a reference to the object at `items[0]` via a GCHandle. That causes a ValueType (like Point) to be boxed, so the following setattr (`.X = 1`) changes the state of the boxed value, not the original unboxed value.

The rule in Python is essentially:

> the result of any attribute or item access is a boxed value

and that can be important in how you approach your code.

Because there are no value type semantics or syntax in Python, you may need to modify your approach. To revisit the previous example, we can ensure that the changes we want to make to an array item aren't "lost" by resetting an array member after making changes to it:

```py
items = System.Array.CreateInstance(Point, 3)
for i in range(3):
    items[i] = Point(0, 0)

# This _will_ work. We get 'item' as a boxed copy of the Point
# object actually stored in the array. After making our changes
# we re-set the array item to update the bits in the array.

item = items[0]
item.X = 1
items[0] = item
```

This is not unlike some of the cases you can find in C# where you have to know about boxing behavior to avoid similar kinds of `lost update` problems (generally because an implicit boxing happened that was not taken into account in the code).

This is the same thing, just the manifestation is a little different in Python. See the .NET documentation for more details on boxing and the differences between value types and reference types.

## 嵌入 Python

**注意**: 因为在 Python for .NET 中运行的 Python 代码本质上是不可验证的，它完全在 CLR 的安全设施监视下运行，因此您应该将对 Python 程序集的使用限制为受信任的代码。

Python 运行时程序集定义了许多公共类，它们提供 Python C-API 所提供功能的子集。

这些了包括 PyObject, PyList, PyDict, PyTuple, 等等。你可以在 "Console.csproj" 项目中回顾 nPython.exe 源代码，它是在 .NET 控制台应用中嵌入 CPython 的例子。有关新的简化嵌入 API，请参阅 GitHub README 页面:

[README.md](https://github.com/pythonnet/pythonnet/blob/master/README.md)

在非常高的级别上，要将 Python 嵌入到应用程序中，您需要这样做:

- 在构建环境中引用 Python.Runtime.dll
- 调用 PythonEngine.Intialize() 来初始化 Python
- 调用 PythonEngine.ImportModule(name) 来加载模块

导入的模块可以在导入时就开始与托管应用程序环境一起工作，否则的话，你也可以显式地查找和调用导入模块中的对象。

有关在应用程序中嵌入 Python 的通用信息，请使用 www.python.org 或谷歌查找(C)示例。因为 Python for .NET 与托管环境紧密集成，所以通常最好导入模块并尽早遵从Python代码，而不是编写大量托管嵌入代码。

**对嵌入用户的重要提示**: Python 不是线程自由的，它使用一个全局解释器锁来确保多线程应用程序与 Python 安全交互。有关这方面的更多信息可以在 www.python.org 网站的 Python C-API 文档中找到。

在托管应用程序中嵌入 Python 时，必须像在 C 或 C++ 应用程序中嵌入 Python 那样管理 GIL。

在与 Python.Runtime 命名空间提供的任何对象或 api 交互之前，调用代码必须通过调用 `PythonEngine.AcquireLock` 方法获得 Python 全局解释器锁。这条规则的唯一例外是 `PythonEngine.Initialize` 方法，它可以在启动时调用，而不需要获取 GIL。

使用完 Python API 后，托管代码必须调用对应的 `PythonEngine.ReleaseLock` 来释放 GIL 并允许其他线程使用 Python。

必须使用 `using` 语句来获取和释放 GIL:

```cs
using (Py.GIL())
{
    PythonEngine.Exec("doStuff()");
}
```

AcquireLock 和 ReleaseLock 方法是对 Python API 中非托管的 `PyGILState_Ensure` 和 `PyGILState_Release` 函数的简单封装，所以这些 API 的文档适用于托管版本。

## Passing C# Objects to the Python Engine

本节演示如何将 C# 对象传递给 Python 运行时。示例使用下面的 `Person` 类:

```cs
public class Person
{
    public Person(string firstName, string lastName)
    {
        FirstName = firstName;
        LastName = lastName;
    }

    public string FirstName { get; set; }
    public string LastName { get; set; }
}
```

为了将 C# 对象传递给 Python 运行时，必须将其转换为 `PyObject`。这是使用 `ToPython()` 扩展方法完成的。然后可以将 `PyObject` 设置为 `PyScope` 中的一个变量。从作用域执行的代码将有权访问这个变量:

```cs
// create a person object
Person person = new Person("John", "Smith");

// acquire the GIL before using the Python interpreter
using (Py.GIL())
{
    // create a Python scope
    using (PyScope scope = Py.CreateScope())
    {
        // convert the Person object to a PyObject
        PyObject pyPerson = person.ToPython();

        // create a Python variable "person"
        scope.Set("person", pyPerson);

        // the person object may now be used in Python
        string code = "fullName = person.FirstName + ' ' + person.LastName";
        scope.Exec(code);
    }
}
```

## 许可证

Python for .NET 基于开源 MIT 许可证发布。许可证的副本包含在发行版中，或者你也可以找到 [license online](http://pythonnet.github.io/LICENSE) 的副本。

这个包的一些发行版包括 C Python 动态库和标准库的副本，它们由 [Python license](http://www.python.org/license.html) 许可。

----
From: http://pythonnet.github.io/