--- 📦 Included since **v1.1.0** ---

#### Summary

The extension methods `IsNotNullOrEmpty()` and `IsNotNullOrWhiteSpace()` return a boolean value that indicates whether the value of the string instance is *not* null / empty / only consisting of whitespace characters.

They mirror the behaviour of the string class's pre-existing methods of similar name (but return the negated result).

#### Example

```C#
// Suppose we have a string variable.
var myString = "foo";

// This library lets you check whether it is not null or empty (or whitespace) using an extension method.
myString.IsNotNullOrEmpty();
myString.IsNotNullOrWhiteSpace();

// In each case a boolean value is returned indicating the answer (would be 'true' here).
```

#### Equivalent to

```C#
// Conventionally, one would check whether the string is not null or empty (or whitespace) like this:
!string.IsNullOrEmpty(myString);
!string.IsNullOrWhiteSpace(myString);
```