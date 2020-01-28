This is a list of all methods in the "Keeper" class.
The class isn't actually accessible from the NuGet package but it is used to logically separate methods for better organization.

* [**KeepOnlyNumbers**()](#KeepOnlyNumbers)
* [**KeepOnlySpecialCharacters**()](#KeepOnlySpecialCharacters)
* [**KeepOnlyLetters**()](#KeepOnlyLetters)

***

### [KeepOnlyNumbers()](#KeepOnlyNumbers)
Removes any non-numerical characters from the string. The method uses the `[^\d]` regular expression to decide which characters aren't numbers.

### [KeepOnlySpecialCharacters()](#KeepOnlySpecialCharacters)
Removes any non-special characters from the string. The method uses the \![char.IsLetterOrDigit()](https://docs.microsoft.com/en-us/dotnet/api/system.char.isletterordigit?view=netcore-3.0) method to decide which characters to remove.

### [KeepOnlyLetters()](#KeepOnlyLetters)
Removes any characters that are not letters from the string. The method uses the `[^a-zA-Z]` regular expression to decide which characters to remove.
