By default when calling C# code from Python Python.NET will only perform the following conversions: primitive Python types to C# counterparts, Python lists to C# arrays, .NET objects previously passed to C# will be unwrapped and treated as themselves. Everything else is passed as an instance of `PyObject`.

If that is not enough (for example, when you have C# wrappers for Python classes), you might want to have custom conversions to be performed on the parameters, passed from Python. In that case, you can implement `IPyArgumentConverter` interface, or derive from `DefaultPyArgumentConverter`, and override its `TryConvertArgument` method. Then you can tell Python.NET to use your converter when trying to call any methods in your class/assembly using `PyArgConverterAttribute`.

For example, the following converter will whenever an `int` parameter is expected try instead to convert the argument value, passed by Python to `string`, and then parse that string into  an `int`.

```csharp
class CustomArgConverter : DefaultPyArgumentConverter {
    public override bool TryConvertArgument(IntPtr pyarg, Type parameterType, bool needsResolution,
                                            out object arg, out bool isOut) {
        if (parameterType != typeof(int))
            // default behavior
            return base.TryConvertArgument(pyarg, parameterType, needsResolution, out arg, out isOut);

        bool isString = base.TryConvertArgument(pyarg, typeof(string), needsResolution,
            out arg, out isOut);
        if (!isString) return false;

        int number;
        if (!int.TryParse((string)arg, out number)) return false;
        arg = number;
        return true;
    }
}
```

It can be attached to a class like this:
```csharp
[PyArgConverter(typeof(CustomArgConverter))]
class CustomArgMarshaling {
    public object LastArgument { get; private set; }
    public void CallWithInt(int value) => this.LastArgument = value;
}
```
and in Python:
```python
clrObject = CustomArgMarshaling()
clrObject.CallWithInt("42")
```

Note, that this attribute annotation will be used for constructors and property accessors too.