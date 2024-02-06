--- 📦 Included since **v1.2.0** ---

#### Summary

The extension method `Shrink()` returns the string with all leading and trailing whitespace removed (i.e. trimmed) and all remaining sequences of whitespace characters replaced with a single space char.

`👻🌴🌴👻☁️👻🌳🌳🌳☁️☁️` → `🌴🌴👻🌳🌳🌳`

Optionally, an alternative replacement can be specified. In addition, the trimming can be disabled.

The string variable this method is invoked on remains unchanged.

#### Underlying Idea

:bulb: This method was inspired by a _heat shrink_. As it contracts, it pushes out the air (i.e. the whitespace) around the edges and applies pressure compressing the air within.

#### Example

```C#
// Suppose we have a string variable containing whitespace.
var myString = "··foo···bar\n";

// By default, the string is trimmed and remaining whitespace is replaced with a single space.
var shrunkString_Default = myString.Shrink();
// Value of 'shrunkString_Default' is "foo·bar" now.

// Alternatively, you can specify your own replacement char.
var shrunkString_CustomReplacement = myString.Shrink('-');
// Value of 'shrunkString_CustomReplacement' is "foo-bar" now.

// Additionally, trimming can be disabled.
var shrunkString_NotTrimmed = myString.Shrink('-', false);
// Value of 'shrunkString_NotTrimmed' is "-foo-bar-" now.

```

#### Equivalent to

```C#
var shrunkString_Default = Regex.Replace(myString.Trim(), @"\s+", " ");
```