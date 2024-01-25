--- 📦 Included since **v1.0.0** ---

#### Summary

The extension method *Toggle()* negates the value of the instance without returning anything.

#### Example

```C#
// Let's define a boolean variable setting it to true.
bool myBool = true;

// Invoking Toggle() negates the instance value.
myBool.Toggle();

// Value of 'myBool' is 'false' now.
```

#### Equivalent to:

```C#
myBool != myBool;
```