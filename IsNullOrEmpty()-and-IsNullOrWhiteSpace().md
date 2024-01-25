--- 📦 Included since **v1.1.0** ---

#### Summary

The extension methods `IsNullOrEmpty()` and `IsNullOrWhiteSpace()` return a boolean value that indicates whether the value of the string instance is null / empty / only consisting of whitespace characters.

They mirror the behaviour of the string class's pre-existing methods of the same name.

#### Example

```C#
// Suppose we have a string variable.
var myString = "foo";

// This library lets you check whether it is null or empty (or whitespace) using an extension method.
myString.IsNullOrEmpty();
myString.IsNullOrWhiteSpace();

// In each case a boolean value is returned indicating the answer (would be 'false' here).
```

#### Equivalent to

```C#
// Conventionally, one would check whether the string is null or empty (or whitespace) like this:
string.IsNullOrEmpty(myString);
string.IsNullOrWhiteSpace(myString);
```