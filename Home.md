## ExtendedTypes (C#) — Features

### Boolean

This library provides extension methods to toggle (i.e. negate the value of) a boolean variable in a straightforward way.

* `Toggle()` _(negate instance, no return value)_ [[↗️|Toggle()]]
* `Toggled()` _(return negated value, don't change instance)_ [[↗️|Toggled()]]
  * → _Alias_: `Not()`

### String

If one wants to check whether a string is null, empty or only consisting of white-space characters, the C# string class does already provide methods for that: _IsNullOrEmpty()_ and _IsNullOrWhiteSpace()_.

This library, however, offers these build-in methods as extension methods:

* `IsNullOrEmpty()` and `IsNullOrWhiteSpace()` [[↗️|IsNullOrEmpty() and IsNullOrWhiteSpace()]]

The newly provided methods mirror the behaviour of the pre-existing ones (in fact, internally, they just invoke them).

Additionally, this library offers the negated versions of these methods:

* `IsNotNullOrEmpty()` and `IsNotNullOrWhiteSpace()` [[↗️|IsNotNullOrEmpty() and IsNotNullOrWhiteSpace()]]