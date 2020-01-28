This is a list of all methods in the "Remover" class.
<br/>The class isn't actually accessible from the NuGet package but it is used to logically separate methods for better organizing them.

* [**Remove**(**IEnumerable\<string>** _removeStrings_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#removeienumerablestring-removestrings)
* [**Remove**(**params string[]** _removeStrings_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#Remove-params-string-removeStrings)
* [**Remove**(**bool** _ignoreCase_, **IEnumerable\<string>** _removeStrings_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#Remove-bool-ignoreCase-IEnumerable<string>-removeStrings)
* [**Remove**(**bool** _ignoreCase_, **params string[]** _removeStrings_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods/LIIIIIIIIIIIIIIIIIIIIINK)
* [**RemoveNumbers**()](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods/LIIIIIIIIIIIIIIIIIIIIINK)
* [**RemoveSpecialCharacters**()](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods/LIIIIIIIIIIIIIIIIIIIIINK)
* [**RemoveLetters**()](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods/LIIIIIIIIIIIIIIIIIIIIINK)
* [**TrimStart**(**string** _trimString_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods/LIIIIIIIIIIIIIIIIIIIIINK)
* [**TrimStart**(**string** _trimString_, **StringComparison** _stringComparison_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods/LIIIIIIIIIIIIIIIIIIIIINK)
* [**TrimStart**(**string** _trimString_, **bool** _ignoreCase_, **CultureInfo** _culture_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods/LIIIIIIIIIIIIIIIIIIIIINK)
* [**TrimEnd**(**string** _trimString_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods/LIIIIIIIIIIIIIIIIIIIIINK)
* [**TrimEnd**(**string** _trimString_, **StringComparison** _stringComparison_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods/LIIIIIIIIIIIIIIIIIIIIINK)
* [**TrimEnd**(**string** _trimString_, **bool** _ignoreCase_, **CultureInfo** _culture_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods/LIIIIIIIIIIIIIIIIIIIIINK)

***

### [Remove(IEnumerable\<string> removeStrings)](#Remove-IEnumerable\<string>-removeStrings)
Iterates through all members of _removeStrings_ and replaces any instances in the original string with the empty string, considering case.

### [Remove(params string[] removeStrings)](#Remove-params-string-removeStrings)
Iterates through all members of _removeStrings_ and replaces any instances in the original string with the empty string considering case.
<br/>_removeStrings_ is specified with the **params** keyword to make it easy to call this method with a variable number of strings, like so `Remove(new string[] { "one", "two", "three", "four", "and", "etc" })`

### [Remove(bool ignoreCase, IEnumerable<string> removeStrings)](#Remove-bool-ignoreCase-IEnumerable\<string>-removeStrings)
Iterates through all members of _removeStrings_ and replaces any instances in the original string with the empty string, considering case if _ignoreCase_ is false.