This is a list of all methods in the "Replacer" class. The class isn't actually accessible from the NuGet package but it is used to logically separate methods for better organization.

* [**Replace**(**string** _newString_, **params string[]** _oldStrings_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Replacer-methods#replacestring-newstring-params-string-oldstrings)
* [**Replace**(**bool** _ignoreCase_, **string** _newString_, **params string[]** _oldStrings_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Replacer-methods#replacebool-ignorecase-string-newstring-params-string-oldstrings)
* [**Replace**(**IEnumerable\<string>** _oldStrings_, **string** _newString_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Replacer-methods#replaceienumerable-oldstrings-string-newstring)
* [**Replace**(**IEnumerable\<string>** _oldStrings_, **string** _newString_, **bool** _ignoreCase_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Replacer-methods#replaceienumerablestring-oldstrings-string-newstring-bool-ignorecase)
* [**Replace**(**string[]** _oldStrings_, **string** _newString_, **bool** _ignoreCase_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Replacer-methods#replacestring-oldstrings-string-newstring-bool-ignorecase)

***

### Replace(string newString, params string[] oldStrings)
_Introduced in version 1.3.0_

<br/>Iterates through the _oldStrings_ array and replaces any occurrence of its members with _newString_. Case sensetive.
<br/>_oldStrings_ is specified with the [params](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/params) keyword to make it easy to call this method with a variable number of strings, like so `Replace("nine", "one", "two", "three", "four", "and", "etc")`.
<br/>
<br/>**Remark:** The order of the strings passed as the _oldStrings_ parameter matters, as the method foreaches over them. Thus, if given the original string "test dominus" and a _newString_ of "word" a parameter of `"st", "test"` will produce the result "teword dominus", while a parameter of `"test", "st"` will produce "word dominus".

<br/>

### Replace(bool ignoreCase, string newString, params string[] oldStrings)
_Introduced in version 1.3.0_

<br/>Iterates through the _oldStrings_ array and replaces any occurrence of its members with _newString_, ignoring case if _ignoreCase_ is true.
<br/>_oldStrings_ is specified with the [params](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/params) keyword to make it easy to call this method with a variable number of strings, like so `Replace("nine", "one", "two", "three", "four", "and", "etc")`.
<br/>
<br/>**Remark:** The order of the strings passed as the _oldStrings_ parameter matters, as the method foreaches over them. Thus, if given the original string "test dominus" and a _newString_ of "word" a parameter of `"st", "test"` will produce the result "teword dominus", while a parameter of `"test", "st"` will produce "word dominus".

<br/>

### Replace(IEnumerable\<string> oldStrings, string newString)
_Introduced in version 1.3.0_

<br/>Iterates through the _oldStrings_ collection and replaces any occurrence of its members with _newString_. Case sensetive.
<br/>
<br/>**Remark:** The order of the strings in the enumerable matters, as the method foreaches over them. Thus, if given the original string "test dominus" and a _newString_ of "word" an enumerable of `"st", "test"` will produce the result "teword dominus", while an enumerable of `"test", "st"` will produce "word dominus".

<br/>

### Replace(IEnumerable\<string> oldStrings, string newString, bool ignoreCase)
_Introduced in version 1.3.0_

<br/>Iterates through the _oldStrings_ collection and replaces any occurrence of its members with _newString_, considering case if _ignoreCase_ is false.
<br/>
<br/>**Remark:** The order of the strings in the enumerable matters, as the method foreaches over them. Thus, if given the original string "test dominus" and a _newString_ of "word" an enumerable of `"st", "test"` will produce the result "teword dominus", while an enumerable of `"test", "st"` will produce "word dominus".

<br/>

### Replace(string[] oldStrings, string newString, bool ignoreCase)
_Introduced in version 1.0.0_
<br/>**Deprecated in version 1.3.0**

<br/>Iterates through the _oldStrings_ array and replaces any occurrence of its members with _newString_, considering case if _ignoreCase_ is false.
<br/>
<br/>**Remark:** The order of the strings passed as the _oldStrings_ parameter matters, as the method foreaches over them. Thus, if given the original string "test dominus" and a _newString_ of "word" a parameter of `"st", "test"` will produce the result "teword dominus", while a parameter of `"test", "st"` will produce "word dominus".