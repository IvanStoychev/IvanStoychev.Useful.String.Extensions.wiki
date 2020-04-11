This is a list of all methods in the "Remover" class.
<br/>The class isn't actually accessible from the NuGet package but it is used to logically separate methods for better organization.

* [**Remove**(**IEnumerable\<string>** _removeStrings_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#removeienumerablestring-removestrings)
* [**Remove**(**params string[]** _removeStrings_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#removeparams-string-removestrings)
* [**Remove**(**bool** _ignoreCase_, **IEnumerable\<string>** _removeStrings_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#removebool-ignorecase-ienumerablestring-removestrings)
* [**Remove**(**bool** _ignoreCase_, **params string[]** _removeStrings_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#removebool-ignorecase-params-string-removestrings)
* [**RemoveNumbers**()](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#removenumbers)
* [**RemoveSpecialCharacters**()](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#removespecialcharacters)
* [**RemoveLetters**()](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#removeletters)
* [**TrimStart**(**string** _trimString_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#trimstartstring-trimstring)
* [**TrimStart**(**string** _trimString_, **StringComparison** _stringComparison_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#trimstartstring-trimstring-stringcomparison-stringcomparison)
* [**TrimStart**(**string** _trimString_, **bool** _ignoreCase_, **CultureInfo** _culture_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#trimstartstring-trimstring-bool-ignorecase-cultureinfo-culture)
* [**TrimEnd**(**string** _trimString_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#trimendstring-trimstring)
* [**TrimEnd**(**string** _trimString_, **StringComparison** _stringComparison_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#trimendstring-trimstring-stringcomparison-stringcomparison)
* [**TrimEnd**(**string** _trimString_, **bool** _ignoreCase_, **CultureInfo** _culture_)](https://github.com/IvanStoychev/Useful.String.Extensions/wiki/Remover-methods#trimendstring-trimstring-bool-ignorecase-cultureinfo-culture)

***

### Remove(IEnumerable\<string> removeStrings)
_Introduced in version 1.1.0_

<br/>Iterates through all members of _removeStrings_ and replaces any instances in the original string with the empty string, considering case.
<br/>
<br/>**Remark:** The order of the strings in the enumerable matters, as the method foreaches over them. Thus, if given the string "test dominus" an enumerable of `"st", "test"` will produce the result "te dominus", while an enumerable of `"test", "st"` will produce " dominus".

<br/>

### Remove(params string[] removeStrings)
_Introduced in version 1.0.0_

<br/>Iterates through all _removeStrings_ strings and replaces any instances in the original string with the empty string, considering case.
<br/>_removeStrings_ is specified with the **params** keyword to make it easy to call this method with a variable number of strings, like so `Remove("one", "two", "three", "four", "and", "etc")`.
<br/>
<br/>**Remark:** The order of the strings matters, as the method foreaches over them. Thus, if given the string "test dominus" a parameter of `"st", "test"` will produce the result "te dominus", while a parameter of `"test", "st"` will produce " dominus".

<br/>

### Remove(bool ignoreCase, IEnumerable\<string> removeStrings)
_Introduced in version 1.1.0_

<br/>Iterates through all members of _removeStrings_ and replaces any instances in the original string with the empty string, considering case if _ignoreCase_ is false.
<br/>
<br/>**Remark:** The order of the strings in the enumerable matters, as the method foreaches over them. Thus, if given the string "test dominus" an enumerable of `"st", "test"` will produce the result "te dominus", while an enumerable of `"test", "st"` will produce " dominus".

<br/>

### Remove(bool ignoreCase, params string[] removeStrings)
_Introduced in version 1.0.0_

<br/>Iterates through all members of _removeStrings_ and replaces any instances in the original string with the empty string, considering case if _ignoreCase_ is false.
<br/>_removeStrings_ is specified with the **params** keyword to make it easy to call this method with a variable number of strings, like so `Remove("one", "two", "three", "four", "and", "etc")`.
<br/>
<br/>**Remark:** The order of the strings matters, as the method foreaches over them. Thus, if given the string "test dominus" a parameter of `"st", "test"` will produce the result "te dominus", while a parameter of `"test", "st"` will produce " dominus".

<br/>

### RemoveNumbers()
_Introduced in version 1.0.0_

<br/>Removes any digit characters from the string. The method uses the `\d-` regular expression to decide which character is a digit.

<br/>

### RemoveSpecialCharacters()
_Introduced in version 1.0.0_

<br/>Removes any characters that are not a letter or a digit from the string. The method uses the `^0-9A-Za-z+` regular expression to decide which characters to remove.

<br/>

### RemoveLetters()
_Introduced in version 1.0.0_

<br/>Removes any letters from the string. The method uses the `A-Za-z` regular expression to decide which character is a letter.

<br/>

### TrimStart(string trimString)
_Introduced in version 1.2.0_

<br/>Removes the specified _trimString_ from the start of the current string, case sensetive.

<br/>

### TrimStart(string trimString, StringComparison stringComparison)
_Introduced in version 1.2.0_

<br/>Removes the specified _trimString_ from the start of the current string, using the specified _stringComparison_ options.

<br/>

### TrimStart(string trimString, bool ignoreCase, CultureInfo culture)
_Introduced in version 1.2.0_

<br/>Removes the specified _trimString_ from the start of the current string, considering case if _ignoreCase_ is false and using the specified _culture_ information for string comparison.

<br/>

### TrimEnd(string trimString)
_Introduced in version 1.2.0_

<br/>Removes the specified _trimString_ from the end of the current string, case sensetive.

<br/>

### TrimEnd(string trimString, StringComparison stringComparison)
_Introduced in version 1.2.0_

<br/>Removes the specified _trimString_ from the end of the current string, using the specified _stringComparison_ options.

<br/>

### TrimEnd(string trimString, bool ignoreCase, CultureInfo culture)
_Introduced in version 1.2.0_

<br/>Removes the specified _trimString_ from the end of the current string, considering case if _ignoreCase_ is false and using the specified _culture_ information for string comparison.