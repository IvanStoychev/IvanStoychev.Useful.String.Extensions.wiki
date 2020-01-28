This is a list of all methods in the "Replacer" class. The class isn't actually accessible from the NuGet package but it is used to logically separate methods for better organization.


* [**Replace**(**IEnumerable\<string>** _oldStrings_, **string** _newString_, **bool** _ignoreCase_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Replacer-methods/#Replace-bool-ignoreCase-string-newString-IEnumerablestring-oldStrings)
* [**Replace**(**string[]** _oldStrings_, **string** _newString_, **bool** _ignoreCase_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Replacer-methods/#Replace-bool-ignoreCase-string-newString-string-oldStrings)

***

### [Replace(IEnumerable\<string> oldStrings, string newString, bool ignoreCase)](#Replace-bool-ignoreCase-string-newString-IEnumerablestring-oldStrings)
_Introduced in version 1.3.0_

<br/>Iterates through the _oldStrings_ collection and replaces any occurrence of its members with _newString_, considering case if _ignoreCase_ is false.

### [Replace(string[] oldStrings, string newString, bool ignoreCase)](#Replace-bool-ignoreCase-string-newString-string-oldStrings)
_Introduced in version 1.0.0_

<br/>Iterates through the _oldStrings_ array and replaces any occurrence of its members with _newString_, considering case if _ignoreCase_ is false.