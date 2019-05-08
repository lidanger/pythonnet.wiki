# Python for .NET

Python for .NET (`pythonnet`) 是一个包，它使 Python 程序员几乎无缝地集成了 Windows 上的 .NET 4.0+ 公共语言运行时 (CLR) 以及 Linux 和 OSX 上的 Mono 运行时。Python for .NET 为 .NET 开发人员提供了一个强大的应用程序脚本工具。使用这个包，您可以让 .NET 应用程序使用脚本，或者使用 .NET 服务和以 CLR (C#，VB.NET，F#，C++ /CLI) 为目标的任何语言编写的组件通过 Python 构建整个应用程序。

注意，这个包没有将 Python 实现为一流的 CLR 语言——它没有从 Python 代码生成托管代码 (IL)。相反，它将 CPython 引擎与 .NET 或 Mono 运行时集成。这种方法允许您使用 CLR 服务并继续使用现有的 Python 代码和 C-API 扩展，同时维护 Python 代码的本机执行速度。如果您对 Python 语言的纯托管代码实现感兴趣，您应该查看 [IronPython](http://www.ironpython.com/) 项目，该项目正在积极开发中。

Python for .NET 目前兼容 Python 发行版 `2.7`, `3.3`, `3.4`, `3.5` 和 `3.6`。当前版本可以在 [Python for .NET 网站](http://pythonnet.github.io/)上找到。要订阅 [Python for .NET 邮件列表](http://mail.python.org/mailman/listinfo/pythondotnet)或阅读列表的[在线档案](http://mail.python.org/pipermail/pythondotnet/)，查看[邮件列表信息](http://mail.python.org/mailman/listinfo/pythondotnet)页面。使用 [Python for .NET 问题跟踪器](http://github.com/pythonnet/pythonnet/issues)来报告问题。

- 本页面提供了 Python for .NET 的详细概述，以及一些基本的使用示例。在包的演示和单元测试中可以找到许多其他的例子。
- 从 github 检出 PythonNet 代码。
- 下载各种版本的 Python 和 CLR 的发行版。

## 安装

Python for .NET 可以作为 [GitHub](https://github.com/pythonnet/pythonnet/releases) 上的源代码版本使用，也可以作为 [Python Package Index](https://pypi.python.org/pypi/pythonnet) 中所有受支持的 Python 版本和公共语言运行时的二进制分发版使用。

源版本是一个自包含的 “私有” 程序集。只需将包解压缩到您想要的任何位置，cd 到该目录，构建解决方案 `python setup.py build_ext --inplace`。一旦在此目录中启动 Python 或 IPython 解释器或将此目录附加到 `sys.path`，那么在 `import clr` 语句之后就可以使用 .NET 程序集了。你也可以运行 `nPython.exe` (`mono nPython.exe` on `*nix`) 来检查python如何嵌入到 .NET 控制台应用程序中。注意，源版本不包含 CPython 运行时的副本，所以在使用源版本之前，您需要在您的机器上安装Python。

**在 Linux/Mono 上运行**: 单元测试显示 PythonNet 可以在 [Mono](http://www.go-mono.com/) 下运行，但是 Mono 运行时缺乏支持，所以仍然可能存在问题。

## 入门指南

A key goal for this project has been that Python for .NET should "work just the way you'd expect in Python", except for cases that are .NET specific (in which case the goal is to work "just the way you'd expect in C#"). In addition, with the IronPython project having established a community, it is my goal that code written for IronPython run without modification under Python for .NET.

If you already know Python, you can probably finish this readme and then refer to .NET docs to figure out anything you need to do. Conversely if you are familiar with C# or another .NET language, you probably just need to pick up one of the many good Python books or read the Python tutorial online to get started.

A good way to start is to interactively explore .NET usage in python interpreter by following along with the examples in this document. If you get stuck, there are also a number of demos and unit tests located in the source directory of the distribution that can be helpful as examples.

## 模块导入

Python for .NET 使 CLR 命名空间本质上可以被当作 Python 包。

```py
from System import String
from System.Collections import *
```

可以以这种方式导入和使用来自任何加载程序集的类型。要加载程序集，请使用 `clr` 模块中的 `AddReference` 函数:

```py
import clr
clr.AddReference("System.Windows.Forms")
from System.Windows.Forms import Form
```

**注意** 早期版本的 Python for .NET 依赖于 “隐式加载” 来支持程序集的自动加载，这些程序集的名称对应于导入的名称空间。为了向后兼容，隐式加载仍然适用，但是在将来的版本中将被删除，因此建议使用 `clr.AddReference` 方法。

除了通常的应用程序库和 GAC 之外，Python for .NET 还使用 PYTHONPATH (sys.path) 来查找要加载的程序集。要确保可以隐式导入程序集，请将包含程序集的目录放在 `sys.path` 中。

## 使用类

Python for .NET 使你可以使用来自 Python 的任何非私有类、结构、接口、枚举或委托。要创建托管类的实例，可以使用标准实例化语法，传递一组匹配托管类的其中一个公共构造函数的参数:

```py
from System.Drawing import Point

p = Point(5, 5)
```

在大多数情况下，Python for .NET 可以根据参数自动确定要调用的正确构造函数。在某些情况下，可能需要在类上调用一个特殊的重载构造函数，该构造函数由一个特殊的 `__overloads__` 特性支持，该属性将很快被弃用，转而支持与 iPy 兼容的 "重载":

```py
from System import String, Char, Int32

s = String.Overloads[Char, Int32]('A', 10)
s = String.__overloads[__Char, Int32]('A', 10)
```

## 使用泛型

Pythonnet 还支持泛型类型。在实例化泛型类型之前，必须绑定泛型类型以创建具体类型。泛型类型支持下标语法来创建绑定类型:

```py
from System.Collections.Generic import Dictionary
from System import *

dict1 = Dictionary[String, String]()
dict2 = Dictionary[String, Int32]()
dict3 = Dictionary[String, Type]()
```

当使用下标语法传递类型列表时，还可以传递与 .NET 类型直接对应的Python 类型子集:

```py
dict1 = Dictionary[str, str]()
dict2 = Dictionary[str, int]()
dict3 = Dictionary[str, Decimal]()
```

当显式选择泛型方法或特定版本的重载方法和构造函数时，这种简写也可以工作 (稍后解释)。

You can also subclass managed classes in Python, though members of the Python subclass are not visible to .NET code. See the `helloform.py` file in the `/demo` directory of the distribution for a simple Windows Forms example that demonstrates subclassing a managed class.

## 字段和属性

您可以获取和设置 CLR 对象的字段和属性，就像它们是常规属性一样:

```py
from System import Environment

name = Environment.MachineName
Environment.ExitCode = 1
```

## 使用索引器

如果托管对象实现了一个或多个索引器，则可以使用标准 Python 索引语法调用索引器:

```py
from System.Collections import Hashtable

table = Hashtable()
table["key 1"] = "value 1"
```

支持重载索引器，使用与 C# 相同的表示法:

```py
items[0, 2]

items[0, 2, 3]
```

## 使用方法

CLR 对象方法的行为类似于普通的 Python 方法。静态方法可以通过类调用，也可以通过类的实例调用。Python 可以访问 CLR 对象的所有公共和受保护的方法:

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

## 重载和泛型方法

While Python for .NET will generally be able to figure out the right version of an overloaded method to call automatically, there are cases where it is desirable to select a particular method overload explicitly.

Methods of CLR objects have an `__overloads__`, which will soon be deprecated in favor of iPy compatible Overloads, attribute that can be used for this purpose:

```py
from System import Console

Console.WriteLine.Overloads[bool](true)
Console.WriteLine.Overloads[str]("true")
Console.WriteLine.__overloads[__int](42)
```

类似地，可以在运行时使用下标语法直接在方法上绑定泛型方法:

```py
someobject.SomeGenericMethod[int](10)
someobject.SomeGenericMethod[str]("10")
```

## 委托和事件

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

## 异常处理

You can raise and catch managed exceptions just the same as you would pure-Python exceptions:

```py
from System import NullReferenceException

try:
    raise NullReferenceException("aiieee!")
except NullReferenceException as e:
    print(e.Message)
    print(e.Source)
```

## 使用数组

类型 `System.Array` 支持下标语法，以便在 Python 中轻松创建托管数组:

```py
from System import Array

myarray = Array[int](10)
```

托管数组支持标准 Python 序列协议:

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

多维数组支持使用与 C# 中使用的表示法相同的方法进行索引:

```py
items[0, 2]

items[0, 2, 3]
```

## 使用集合

Managed arrays and managed objects that implement the IEnumerable interface can be iterated over using the standard iteration Python idioms:

```py
domain = System.AppDomain.CurrentDomain

for item in domain.GetAssemblies():
    name = item.GetName()
```

## 使用 COM 组件

Using Microsoft-provided tools such as `aximp.exe` and `tlbimp.exe`, it is possible to generate managed wrappers for COM libraries. After generating such a wrapper, you can use the libraries from Python just like any other managed code.

Note: currently you need to put the generated wrappers in the GAC, in the PythonNet assembly directory or on the PYTHONPATH in order to load them.

## 类型转换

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

这些包括 PyObject, PyList, PyDict, PyTuple, 等等。你可以在 "Console.csproj" 项目中回顾 nPython.exe 源代码，它是在 .NET 控制台应用中嵌入 CPython 的例子。有关新的简化嵌入 API，请参阅 GitHub README 页面:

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

AcquireLock 和 ReleaseLock 方法是对 Python API 中的非托管函数 `PyGILState_Ensure` 和 `PyGILState_Release` 的简单封装，所以这些 API 的文档适用于托管版本。

## 将 C# 对象传递给 Python 引擎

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