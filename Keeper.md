This is a list of all methods in the "Keeper" class.
The class isn't actually accessible from the NuGet package but it is used to logically separate methods for better organization.

* [**KeepOnlyNumbers**()](#keeponlynumbers)
* [**KeepOnlySpecialCharacters**()](#keeponlyspecialcharacters)
* [**KeepOnlyLetters**()](#keeponlyletters)

***

### KeepOnlyNumbers() <a name="keeponlynumbers"/>
_Introduced in version 1.0.0_

<br/>Removes any non-numerical characters from the string. The method uses the `[^\d]` regular expression to decide which characters aren't numbers.

<br/>

### KeepOnlySpecialCharacters() <a name="keeponlyspecialcharacters"/>
_Introduced in version 1.0.0_

<br/>Removes any non-special characters from the string. The method uses the \![char.IsLetterOrDigit()](https://docs.microsoft.com/en-us/dotnet/api/system.char.isletterordigit?view=netcore-3.0) method to decide which characters to remove.

<br/>

### KeepOnlyLetters() <a name="keeponlyletters"/>
_Introduced in version 1.0.0_

<br/>Removes any characters that are not letters from the string. The method uses the `[^a-zA-Z]` regular expression to decide which characters to remove.
