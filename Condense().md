--- 📦 Included since **v1.2.0** ---

#### Summary

The extension method `Condense()` returns the string with all sequences of identical characters replaced with just one instance each.

`🌳🌳🌴🌴👻👻☁️🌳🌳🌳` → `🌳🌴👻☁️🌳`

❗ Different types of whitespace (space, tab, etc.) are represented by distinct chars, and, therefore, are not considered identical.

The method behaviour can be modified using these options:
* _Default_: All kinds of characters are condensed.
* _OnlyWhiteSpace_: Only whitespace characters are condensed.
* _IgnoreCase_: The upper- and lowercase form of a character are treated as identical. Nevertheless, the leading character of each sequence retains its case in the result.

The string variable this method is invoked on remains unchanged.

#### Example

```C#
// Suppose we have a string variable with sequences of the same character.
var myString = "··\t··FfoooBaAr";

// By default, all kinds of characters are condensed.
var condensedString_Default = myString.Condense();
// Value of 'condensedString_Default' is "·\t·FfoBaAr" now.

// Option: OnlyWhiteSpace.
var condensedString_OnlyWhiteSpace = myString.Condense(StringCondenseOptions.OnlyWhiteSpace);
// Value of 'condensedString_OnlyWhiteSpace' is "·\t·FfoooBaAr" now.

// Option: IgnoreCase.
var condensedString_IgnoreCase = myString.Condense(StringCondenseOptions.IgnoreCase);
// Value of 'condensedString_IgnoreCase' is "·\t·FoBar" now.

```