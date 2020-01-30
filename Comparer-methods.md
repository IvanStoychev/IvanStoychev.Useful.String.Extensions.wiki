This is a list of all methods in the "Comparer" class.
The class isn't actually accessible from the NuGet package but it is used to logically separate methods for better organization.

* [**Contains**(**IEnumerable<string>** _keywords_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Comparer-methods#containsienumerable-keywords)
* [**Contains**(**params string[]** _keywords_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Comparer-methods#containsparams-string-keywords)
* [**Contains**(**IEnumerable<char>** _keychars_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Comparer-methods#containsienumerable-keychars)
* [**Contains**(**params char[]** _keychars_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Comparer-methods#containsparams-char-keychars)
* [**Contains**(**StringComparison** _comparison_, **IEnumerable<string>** _keywords_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Comparer-methods#containsstringcomparison-comparison-ienumerable-keywords)
* [**Contains**(**StringComparison** _comparison_, **params string[]** _keywords_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Comparer-methods#containsstringcomparison-comparison-params-string-keywords)
* [**Contains**(**StringComparison** _comparison_, **IEnumerable<char>** _keychars_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Comparer-methods#containsstringcomparison-comparison-ienumerable-keychars)
* [**Contains**(**StringComparison** _comparison_, **params char[]** _keychars_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Comparer-methods#containsstringcomparison-comparison-params-char-keychars)

***

### Contains(IEnumerable<string> keywords)
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the strings in _keywords_ occur in this string.
<br/>The order in the IEnumerable matters, because the method foreaches over it.

### Contains(params string[] keywords)
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the strings in _keywords_ occur in this string.
<br/>_keywords_ is specified with the **params** keyword to make it easy to call this method with a variable number of strings, like so `Contains("one", "two", "three", "four", "and", "etc")`

### Contains(IEnumerable<char> keychars)
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the characters in _keychars_ occur in this string.
<br/>The order in the IEnumerable matters, because the method foreaches over it.

### Contains(params char[] keychars)
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the characters in _keychars_ occur in this string.
<br/>_keychars_ is specified with the **params** keyword to make it easy to call this method with a variable number of characters, like so `Contains('o', 't', 'e', 'r', 'd', 'c')`.
<br/>The order in the char array matters, because the method foreaches over it.

### Contains(StringComparison comparison, IEnumerable<string> keywords)
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the strings in _keywords_ occur in this string, using the specified comparison rules.
<br/>The order in the IEnumerable matters, because the method foreaches over it.

### Contains(StringComparison comparison, params string[] keywords)
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the strings in _keywords_ occur in this string, using the specified comparison rules.
<br/>_keywords_ is specified with the **params** keyword to make it easy to call this method with a variable number of strings, like so `Contains(StringComparison.Ordinal, "one", "two", "three", "four", "and", "etc")`.
<br/>The order in the string array matters, because the method foreaches over it.

### Contains(StringComparison comparison, IEnumerable<char> keychars)
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the characters in _keychars_ occur in this string.
<br/>The order in the IEnumerable matters, because the method foreaches over it.

### Contains(StringComparison comparison, params char[] keychars)
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the characters in _keychars_ occur in this string, using the specified comparison rules.
<br/>_keychars_ is specified with the **params** keyword to make it easy to call this method with a variable number of characters, like so `Contains(StringComparison.Ordinal, 'o', 'q', 'w', 's', 'h', 'x')`.
<br/>The order in the char array matters, because the method foreaches over it.