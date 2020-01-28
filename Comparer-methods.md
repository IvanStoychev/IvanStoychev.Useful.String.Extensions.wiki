This is a list of all methods in the "Comparer" class.
The class isn't actually accessible from the NuGet package but it is used to logically separate methods for better organization.

* [**Contains**(**IEnumerable<string>** _keywords_)](ooooooooooooooooooooooooo)
* [**Contains**(**params string[]** _keywords_)](ooooooooooooooooooooooooo)
* [**Contains**(**IEnumerable<char>** _keychars_)](ooooooooooooooooooooooooo)
* [**Contains**(**params char[]** _keychars_)](ooooooooooooooooooooooooo)
* [**Contains**(**StringComparison** _comparison_, **IEnumerable<string>** _keywords_)](ooooooooooooooooooooooooo)
* [**Contains**(**StringComparison** _comparison_, **params string[]** _keywords_)](ooooooooooooooooooooooooo)
* [**Contains**(**StringComparison** _comparison_, **IEnumerable<char>** _keychars_)](ooooooooooooooooooooooooo)
* [**Contains**(**StringComparison** _comparison_, **params char[]** _keychars_)](ooooooooooooooooooooooooo)

***

### KeepOnlyNumbers()
_Introduced in version 1.0.0_

<br/>Removes any non-numerical characters from the string. The method uses the `[^\d]` regular expression to decide which characters aren't numbers.

### KeepOnlySpecialCharacters()
_Introduced in version 1.0.0_

<br/>Removes any non-special characters from the string. The method uses the \![char.IsLetterOrDigit()](https://docs.microsoft.com/en-us/dotnet/api/system.char.isletterordigit?view=netcore-3.0) method to decide which characters to remove.

### KeepOnlyLetters()
_Introduced in version 1.0.0_

<br/>Removes any characters that are not letters from the string. The method uses the `[^a-zA-Z]` regular expression to decide which characters to remove.
