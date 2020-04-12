This is a list of all methods in the "Comparer" class.
The class isn't actually accessible from the NuGet package but it is used to logically separate methods for better organization.

* [Contains (**IEnumerable\<string\>** _keywords_)](#contains-ienumerablestring-keywords)
* [Contains (**params string[]** _keywords_)](#contains-params-string-keywords)
* [Contains (**IEnumerable\<char\>** _keychars_)](#contains-ienumerablechar-keychars)
* [Contains (**params char[]** _keychars_)](#contains-params-char-keychars)
* [Contains (**StringComparison** _comparison_, **IEnumerable\<string\>** _keywords_)](#contains-stringcomparison-comparison-ienumerablestring-keywords)
* [Contains (**StringComparison** _comparison_, **params string[]** _keywords_)](#contains-stringcomparison-comparison-params-string-keywords)
* [Contains (**StringComparison** _comparison_, **IEnumerable\<char\>** _keychars_)](#contains-stringcomparison-comparison-ienumerablechar-keychars)
* [Contains (**StringComparison** _comparison_, **params char[]** _keychars_)](#contains-stringcomparison-comparison-params-char-keychars)

***

### Contains (**IEnumerable\<string\>** _keywords_) <a name="contains-ienumerablestring-keywords"/>
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the strings in _keywords_ occur in this string.

<br/>

### Contains (**params string[]** _keywords_) <a name="contains-params-string-keywords"/>
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the strings in _keywords_ occur in this string.
<br/>_keywords_ is specified with the **params** keyword to make it easy to call this method with a variable number of strings, like so `Contains("one", "two", "three", "four", "and", "etc")`.

<br/>

### Contains (**IEnumerable\<char\>** _keychars_) <a name="contains-ienumerablechar-keychars"/>
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the characters in _keychars_ occur in this string.

<br/>

### Contains (**params char[]** _keychars_) <a name="contains-params-char-keychars"/>
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the characters in _keychars_ occur in this string.
<br/>_keychars_ is specified with the **params** keyword to make it easy to call this method with a variable number of characters, like so `Contains('o', 't', 'e', 'r', 'd', 'c')`.

<br/>

### Contains (**StringComparison** _comparison_, **IEnumerable\<string\>** _keywords_) <a name="contains-stringcomparison-comparison-ienumerablestring-keywords"/>
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the strings in _keywords_ occur in this string, using the specified comparison rules.

<br/>

### Contains (**StringComparison** _comparison_, **params string[]** _keywords_) <a name="contains-stringcomparison-comparison-params-string-keywords"/>
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the strings in _keywords_ occur in this string, using the specified comparison rules.
<br/>_keywords_ is specified with the **params** keyword to make it easy to call this method with a variable number of strings, like so `Contains(StringComparison.Ordinal, "one", "two", "three", "four", "and", "etc")`.

<br/>

### Contains (**StringComparison** _comparison_, **IEnumerable\<char\>** _keychars_) <a name="contains-stringcomparison-comparison-ienumerablechar-keychars"/>
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the characters in _keychars_ occur in this string.

<br/>

### Contains (**StringComparison** _comparison_, **params char[]** _keychars_) <a name="contains-stringcomparison-comparison-params-char-keychars"/>
_Introduced in version 1.1.0_

<br/>Returns a boolean indicating whether any of the characters in _keychars_ occur in this string, using the specified comparison rules.
<br/>_keychars_ is specified with the **params** keyword to make it easy to call this method with a variable number of characters, like so `Contains(StringComparison.Ordinal, 'o', 'q', 'w', 's', 'h', 'x')`.