--- 📦 Included since **v1.0.0** ---

#### Summary

The extension method `Toggled()` returns the negated instance value without changing the variable itself.

Since **v1.1.0** an alias for this method exists: `Not()`.

#### Example

```C#
// Let's define a boolean variable setting it to true.
bool myBool = true;

// Invoking Toggled() returns the negated instance value.
var returnedValue = myBool.Toggled();

// Value of 'myBool' is still 'true'.
// Value of 'returnedValue' is 'false'.
```

#### Equivalent to

```C#
var returnedValue = !myBool;
```