--- 📦 Included since **v1.2.0** ---

#### Summary

The extension method `SquashWhiteSpace()` returns the string with all sequences of whitespace characters replaced with a single space char.

`👻🌴🌴👻☁️👻🌳🌳🌳☁️☁️` → `👻🌴🌴👻🌳🌳🌳👻`

Optionally, an alternative replacement can be specified.

The string variable this method is invoked on remains unchanged.

#### Example

```C#
// Suppose we have a string variable containing whitespace.
var myString = "foo···bar\n";

// By default, whitespace is replaced with a single space.
var squashedString_Default = myString.SquashWhiteSpace();
// Value of 'squashedString_Default' is "foo·bar·" now.

// Alternatively, you can specify your own replacement char.
var squashedString_CustomReplacement = myString.SquashWhiteSpace('-');
// Value of 'squashedString_CustomReplacement' is "foo-bar-" now.

// If the replacement is set to null, whitespace is removed entirely.
var squashedString_ReplacementIsNull = myString.SquashWhiteSpace(null);
// Value of 'squashedString_ReplacementIsNull' is "foobar" now.

```

#### Equivalent to

```C#
var squashedString_Default = Regex.Replace(myString, @"\s+", " ");
```